# 多办公点网络与基础设施统一监控方案

基于 **Docker Compose + VictoriaMetrics + Prometheus / vmagent + Blackbox Exporter + SNMP Exporter + Node Exporter + Grafana** 构建的多地办公网络与硬件基础设施监控平台，涵盖 **上海总部（中心存储与展示）** 及 **香港、成都分部（边缘采集与中转）** 的完整配置与 Grafana 看板模板。

> 本项目整理自当时三地自用的网络与基础设施监控落地配置方案，经脱敏整理后开源分享，供参考与按需二次改造。

---

## 1. 项目背景与选型思路

### 1.1 为什么做这套系统
最初的目标很简单：**把上海、香港、成都三个办公点的网络质量、无线状态和物理服务器情况整合到同一套监控里**，不用再各地分别看散落的面板，打开一个 Grafana 就能按地区切换、统一排查问题。

### 1.2 为什么选择 VictoriaMetrics + vmagent（通俗原理）
在三地联网监控里，最头疼的是**跨地区网络不稳定**，特别是**香港到上海**这一段链路经常出现波动。

如果直接从上海总部跨着公网或专线去远程采集香港、成都的设备，会遇到两个大问题：
1. **SNMP 默认走的是 UDP 协议**：UDP 就像“寄平信”，发出去后不管对方收没收到，也没有自动重传机制。只要跨地网络稍微抖动或丢几个包，采集就会直接失败，图表上动不动就断一截、缺数据。
2. **网络抖动时数据容易白采**：普通拉取模式一旦当时没连上，那个时间点的数据就彻底没了。

所以这套方案采用了**「分部就近先采 + 本地硬盘先攒着 + 网络好了再补发」**的思路：
- **本地采集不丢包**：在每个分部本地放一个轻量级的 `vmagent`，让它在**同城局域网内**就近去采集当地的华为 AC、Dell 服务器和拨测数据。内网环境几乎不丢包，先把数据稳稳拿到手。
- **断网/抖动先存硬盘，恢复后自动一起发**：给 `vmagent` 配了本地缓存目录（`-remoteWrite.tmpDataPath=/vmagent-data`，对应宿主机 `vmagent/data`）。平时网络顺畅时，数据会实时压缩后走 HTTP/TCP 发给上海总部；**一旦遇到香港到上海网络抖动或临时断开，发不出去的数据不会扔掉，而是自动先写进本地硬盘队列里攒着；等网络恢复通畅，`vmagent` 会自动把积压的数据打包补发给总部的 VictoriaMetrics**，监控曲线基本不会断档。
- **为什么选 VictoriaMetrics 做中心存储**：相比只用单机 Prometheus 存长期历史数据，VictoriaMetrics 更省内存和磁盘空间，天然适合接收各地 `remote_write` 汇总过来的数据，而且完全兼容 Prometheus 查询语法，Grafana 选 Prometheus 数据源就能直接连。

### 1.3 三地实际部署环境
这套配置全部基于 Docker Compose 落地，各地根据手头的硬件条件采用了不同的跑法：
- **上海总部 & 香港分部**：直接利用机房现有的 **PVE（x86）虚拟化平台** 各开了一台虚拟机，在里面用 Docker Compose（`network_mode: host`）一键跑起监控服务。
- **成都分部**：当时成都现场手头没有多余的服务器，为了尽快把三地监控拼齐，直接利旧了一台**闲置的旧 Mac 笔记本**，在上面装了 Docker Desktop 把采集节点跑起来，同样稳定往上海总部回传数据（因为 macOS 下 Docker 不支持 `host` 网络模式，所以 `monitoring-cd` 中采用端口映射方式运行）。

---

## 2. 整体架构与数据流

采用「**中心集中存储展示 + 分部轻量采集回传**」架构：

- **上海总部（PVE x86 虚拟机）**：部署 `VictoriaMetrics` 作为统一长期时序存储与查询入口；本地 `Prometheus` 采集上海本地探测及硬件指标并 `remote_write` 至 `VictoriaMetrics`；`Grafana` 统一对接 `VictoriaMetrics` 展示三地数据。
- **香港 / 成都分部主节点（香港 PVE x86 虚拟机 / 成都旧 Mac + Docker）**：使用轻量级 `vmagent` 采集本地无线探测、华为 AC/AP 及 Dell 服务器指标，通过本地磁盘队列缓存后 `remote_write` 回传总部 `VictoriaMetrics`，同时开放 `8429` 端口接收后续有线探测节点的汇聚转发。
- **分部有线扩展节点（可选）**：仅运行 `vmagent`、`Blackbox Exporter` 和 `Node Exporter`，将数据推送至分部主节点 `vmagent:8429`，再由分部主节点统一汇总回传总部。

```mermaid
flowchart LR
    subgraph HQ["上海总部 - PVE x86 虚拟机 (ShangHai)"]
        SH_PROM["Prometheus (9090)"]
        SH_BB["Blackbox Exporter (9115)"]
        SH_SNMP["SNMP Exporter<br/>iDRAC:9116 / Huawei:9117"]
        VM["VictoriaMetrics (8428)<br/>统一时序存储与查询"]
        GF["Grafana<br/>统一可视化看板"]

        SH_BB --> SH_PROM
        SH_SNMP --> SH_PROM
        SH_PROM -- "remote_write" --> VM
        VM --> GF
    end

    subgraph Branch["分部主节点 - 香港 PVE x86 / 成都旧 Mac (HongKong / ChengDu)"]
        BR_AGENT["vmagent (8429)<br/>本地采集 + 磁盘队列缓存 + 中转"]
        BR_BB["Blackbox Exporter (9115)"]
        BR_SNMP["SNMP Exporter<br/>iDRAC:9116 / Huawei:9117"]
        BR_NODE["Node Exporter (9100)"]

        BR_BB --> BR_AGENT
        BR_SNMP --> BR_AGENT
        BR_NODE --> BR_AGENT
    end

    subgraph Wired["分部有线扩展节点 (可选)"]
        W_AGENT["vmagent"]
        W_BB["Blackbox Exporter (9115)"]
        W_BB --> W_AGENT
    end

    W_AGENT -- "remote_write<br/>(:8429)" --> BR_AGENT
    BR_AGENT -- "remote_write + 断点续传<br/>(:8428)" --> VM
```

---

## 3. 目录结构

```text
.
├── README.md                                  # 项目说明与部署指南
├── .gitignore                                 # 忽略 .DS_Store、*.bak 及运行时数据文件
├── dashboards/                                # Grafana 监控面板 JSON 模板
│   ├── Grafana-网站与DNS测速监控面板.json       # 黑盒测速与 DNS 监控面板
│   ├── Grafana-无线网络监控.json               # 华为 AC/AP 无线网络监控面板
│   └── Grafana-Dell服务器监控.json             # Dell iDRAC 物理机硬件监控面板
├── monitoring-sh/                             # 上海总部（PVE x86 虚拟机）
│   ├── README.md
│   ├── docker-compose.yml
│   ├── prometheus/conf/                       # Prometheus 采集与黑盒目标配置
│   ├── victoria-metrics/data/                 # VictoriaMetrics 数据目录
│   ├── blackbox-exporter/conf/                # Blackbox 探测模块配置
│   └── snmp-exporter/conf/                    # Dell iDRAC & 华为 AC SNMP 配置
├── monitoring-hk/                             # 香港分部（PVE x86 虚拟机）
│   ├── README.md
│   ├── docker-compose.yml
│   ├── vmagent/conf/                          # vmagent 采集与目标配置
│   ├── vmagent/data/                          # vmagent 本地断点缓存队列目录
│   ├── blackbox-exporter/conf/
│   └── snmp-exporter/conf/
└── monitoring-cd/                             # 成都分部（旧 Mac 笔记本 + Docker Desktop）
    ├── README.md
    ├── docker-compose.yml
    ├── vmagent/conf/                          # vmagent 采集与目标配置
    ├── vmagent/data/                          # vmagent 本地断点缓存队列目录
    ├── blackbox-exporter/conf/
    └── snmp-exporter/conf/
```

---

## 4. 核心监控能力

### 4.1 网站与 DNS 黑盒探测
- 基于 `Blackbox Exporter` 提供多种探测模块：
  - `http_2xx`：常规 HTTPS/HTTP 站点可用性与状态码探测
  - `http_cloudflare`：针对启用 Cloudflare 防护的站点（适配浏览器 User-Agent 与常见放行状态码）
  - `http_2xx_fengjin`：针对特定外部 AI/SaaS 服务的探测模块
  - `icmp`：针对公共 DNS 与网关的 ICMP 连通性与延迟探测
- 通过 `probe_freq` 区分高频（`fast`，15s~20s）与低频（`slow`，300s~10m）拨测任务，通过 `net_type` 区分有线（`wired`）与无线（`wireless`）。
- 看板覆盖目标连通性、Ping/HTTP 总延迟、HTTP 状态码趋势（排查 403/503 拦截）、平均 DNS 查询耗时与 SSL 证书剩余有效期。

### 4.2 华为无线网络监控
- 基于 `SNMP Exporter` 采集 Huawei AirEngine 9700 系列 AC 及下挂 AP、终端（STA）指标（`snmp_huawei.yml`）。
- 支持 AC 核心 CPU/内存使用率、设备温度、运行时长与总流量；全局在线终端数趋势；AP 在线状态、CPU/内存 Top 5 与流量统计；终端信号强度（RSSI）排行、流量详情及单用户 AP 漫游轨迹回溯。
- 采集阶段通过 `metric_relabel_configs` 将终端用户名（`hwWlanStaUsername`）统一规整为小写。

### 4.3 Dell 服务器硬件监控
- 基于 `SNMP Exporter` 采集 Dell iDRAC 硬件指标（`snmp_idrac.yml`），拆分 `idrac_system`、`idrac_hardware`、`idrac_power`、`idrac_storage`、`idrac_frupci` 五个模块按需拉取。
- 涵盖物理机全局健康状态、电源与实时功耗、BIOS/固件状态、系统事件日志数、风扇与温度传感器、机箱入侵检测、内存、RAID 控制器/物理硬盘健康与速率、网卡及 PCI/FRU 资产信息。

---

## 5. 统一标签规范

为支持跨地域、多网络类型的统一聚合与 Grafana 下钻筛选，各采集端统一采用如下核心标签：

| 标签名 | 示例值 | 说明 |
| :--- | :--- | :--- |
| `region` | `ShangHai` / `HongKong` / `ChengDu` | 办公地点标识 |
| `net_type` | `wired` / `wireless` | 探测所在网络类型（有线 / 无线） |
| `probe_freq` | `fast` / `slow` | 黑盒探测频率分级（高频 / 低频） |
| `group` | `web_sites` / `dns_servers` / `内部网站` | 探测目标分组 |
| `brand` | `Huawei` / `Dell` | 硬件设备品牌 |
| `role` | `AC` / `server` / `monitoring-agent` | 设备或节点角色 |
| `device_name` | `SH-AC-01` / `HK-Dell-01` | 设备逻辑名称 |

---

## 6. 端口清单

| 端口 | 服务 | 用途说明 |
| :--- | :--- | :--- |
| `8428` | VictoriaMetrics | 接收各地 `remote_write` 写入（`/api/v1/write`），提供 Prometheus 兼容查询接口给 Grafana |
| `8429` | vmagent | 分部采集器管理端口，同时作为分部内有线扩展节点的 `remote_write` 中转汇聚入口 |
| `9090` | Prometheus | 总部本地采集器（采集上海本地指标并转发至 VictoriaMetrics） |
| `9100` | Node Exporter | 分部采集主机自身系统资源监控 |
| `9115` | Blackbox Exporter | HTTP / ICMP 黑盒网络拨测端口 |
| `9116` | SNMP Exporter (Dell) | Dell iDRAC SNMP 指标采集端口 |
| `9117` | SNMP Exporter (Huawei) | 华为 AC/AP SNMP 指标采集端口 |

---

## 7. 快速部署指南

> 推荐提前安装 Docker 与 Docker Compose；Linux 虚拟机（上海/香港）建议将对应目录拷贝至 `/opt/monitoring` 下运行，macOS 节点（成都）建议放在 `/Users/<你的用户名>/monitoring` 下并在 Docker Desktop 中授权共享该目录。

### 7.1 总部部署（上海 `monitoring-sh/`）

1. 将 `monitoring-sh/` 拷贝至服务器 `/opt/monitoring`：
   ```bash
   mkdir -p /opt/monitoring
   cp -r monitoring-sh/* /opt/monitoring/
   cd /opt/monitoring
   ```
2. 按实际环境修改配置文件中的占位内容：
   - `prometheus/conf/prometheus.yml`：检查无线/有线 Blackbox Exporter 地址及 `remote_write` 地址。
   - `prometheus/conf/blackbox_targets.yml`：替换为实际需要探测的内外部站点与 DNS。
   - `prometheus/conf/prometheus_dell.yml`、`prometheus/conf/prometheus_huawei_ac.yml`：填入实际 Dell iDRAC 与华为 AC 管理 IP。
   - `snmp-exporter/conf/snmp_idrac.yml`、`snmp_huawei.yml`：将 `community` 替换为实际只读 SNMP 团体字（或配置 SNMPv3）。
3. 启动并验证服务：
   ```bash
   docker compose up -d
   curl http://127.0.0.1:8428/health
   curl 'http://127.0.0.1:9115/probe?target=https://www.baidu.com/&module=http_2xx' | grep probe_success
   ```

### 7.2 分部部署（香港 `monitoring-hk/` / 成都 `monitoring-cd/`）

1. 拷贝对应目录到目标主机（Linux 放到 `/opt/monitoring`，Mac 放到 `/Users/<你的用户名>/monitoring`）：
   ```bash
   # 以香港为例
   mkdir -p /opt/monitoring
   cp -r monitoring-hk/* /opt/monitoring/
   cd /opt/monitoring
   ```
2. 修改关键配置：
   - `docker-compose.yml`：将 `-remoteWrite.url` 修改为总部 VictoriaMetrics 实际可达地址（例如 `http://<HQ_VM_IP>:8428/api/v1/write`）；若是成都 Mac 节点，同步将挂载路径中的 `mac-user` 替换为实际 macOS 用户名。
   - `vmagent/conf/*_blackbox_targets.yml`：配置需要从分部探测的目标站点与 DNS。
   - `vmagent/conf/*_huawei_ac.yml` / `*_dell.yml`：填写分部实际的 AC 与 iDRAC IP，并在 `snmp-exporter/conf/` 中更新对应的 SNMP 认证凭据。
3. 启动并确认数据成功回传总部：
   ```bash
   docker compose up -d
   curl http://127.0.0.1:8429/targets
   curl http://<HQ_VM_IP>:8428/health
   ```

> 更详细的单节点排查命令与有线扩展节点接入方式，可参考各子目录下的 `monitoring-sh/README.md`、`monitoring-hk/README.md` 与 `monitoring-cd/README.md`。

### 7.3 Grafana 看板导入

1. 在 Grafana 中新增 **Prometheus** 类型数据源，URL 填写总部 VictoriaMetrics 地址：`http://<HQ_VM_IP>:8428`。
2. 依次导入 `dashboards/` 目录下的三个 JSON 文件并绑定上述数据源：
   - `dashboards/Grafana-网站与DNS测速监控面板.json`
   - `dashboards/Grafana-无线网络监控.json`
   - `dashboards/Grafana-Dell服务器监控.json`

---

## 8. SNMP 配置文件生成说明

各部署包中的 `snmp-exporter/conf/snmp_huawei.yml`（华为 AirEngine 9700 AC/AP）和 `snmp-exporter/conf/snmp_idrac.yml`（Dell PowerEdge iDRAC）均通过 **Prometheus 官方 [`snmp_exporter`](https://github.com/prometheus/snmp_exporter) 的 `generator` 工具**结合设备厂商提供的 **MIB 文件**自动生成（文件首行均有 `auto-generated using snmp_exporter generator` 标识），不建议手工编写 OID 映射。

如需新增设备型号或根据固件版本调整采集指标，请按以下步骤重新生成：

1. **下载厂商 MIB 与标准基础 MIB**
   - **华为无线设备**：从华为技术支持官网下载对应 AC 型号/软件版本的 MIB 包（包含 `HUAWEI-WLAN-*`、`HUAWEI-ENTITY-*` 等相关 MIB 文件）。
   - **Dell 服务器 iDRAC**：从 Dell 官方支持页面下载 iDRAC / OpenManage MIB 包（如 `IDRAC-MIB-SMIv2.mib`）。
   - **基础依赖 MIB**：从 `snmp_exporter/generator` 仓库执行 `make mibs` 拉取标准 IETF/IANA 基础 MIB，将厂商 MIB 一并放入工作目录的 `mibs/` 文件夹中。
2. **编写 `generator.yml`**
   - 在 `auths` 中定义认证模块（例如 `public_v2`、`idrac_auth`）。
   - 在 `modules` 中定义模块名（如 `huawei_airengine_9700`、`idrac_system` 等）以及需要 `walk` / `get` 的表名、指标名和索引 `lookups`。
3. **使用 `snmp_exporter` 的 `generator` 生成 YAML**
   - **Docker 方式（推荐）**：
     ```bash
     docker run --rm -it \
       -v $(pwd):/opt \
       prom/snmp-generator generate \
       --config.file=/opt/generator.yml \
       --output-path=/opt/snmp.yml
     ```
   - **源码编译方式**：
     ```bash
     git clone https://github.com/prometheus/snmp_exporter.git
     cd snmp_exporter/generator
     make generator mibs
     # 将厂商 MIB 放入 mibs/ 目录并准备好 generator.yml
     ./generator generate -m ./mibs -g ./generator.yml -o snmp.yml
     ```
4. **部署与维护提示**
   - 将生成的配置文件重命名为 `snmp_huawei.yml` 或 `snmp_idrac.yml`，并替换对应部署包 `snmp-exporter/conf/` 下的文件。
   - 生成时建议将 `community` 保持为占位符（如 `snmp-password`），正式部署到服务器后再修改为实际只读团体字（或改用 SNMPv3）。
   - 不同固件版本的设备 MIB 定义可能存在差异，若出现部分指标缺失或索引异常，请下载对应设备版本的 MIB 重新生成。

---

## 9. 安全与脱敏说明

本仓库面向开源分享已做以下脱敏与清理处理；在用于实际生产部署时请按需还原或替换：

- **业务域名脱敏**：已将原配置中的企业内部业务系统域名统一替换为公开常用示例域名（`https://www.baidu.com/`、`https://www.qq.com/`、`https://www.163.com/`、`https://www.sina.com.cn/`、`https://www.jd.com/`、`https://www.cloudflare.com/`），实际部署时请替换为真实业务探测地址。
- **IP 地址说明**：仓库中不包含真实公网/外网业务 IP（仅保留 `8.8.8.8`、`1.1.1.1`、`223.5.5.5` 作为公共 DNS 拨测目标）；配置文件中保留的内网示例 IP（如 `172.16.x.x`）请根据现场实际网络规划进行替换。
- **个人与设备隐私清理**：已清除 `dashboards/Grafana-无线网络监控.json` 中导出时自动带出的员工用户名、终端 MAC 地址、AP MAC 地址及办公区 AP 名称默认值，并将成都配置中的本机 macOS 用户名替换为 `mac-user`。
- **冗余文件与凭据保护**：已删除各部署目录下的 `.DS_Store` 系统文件及 `.bak` 备份文件，并通过 `.gitignore` 防止再次提交；`snmp_huawei.yml` 与 `snmp_idrac.yml` 中的 `community` 已脱敏为占位符 `snmp-password`，切勿将真实生产凭据提交至公开代码仓库。

---

## 10. 开源协议

本项目基于 **MIT License** 开源，详见 [LICENSE](./LICENSE) 文件，你可以自由地使用、修改、复用和分发本仓库中的配置与模板。

本仓库所涉及的第三方开源组件与服务镜像（如 VictoriaMetrics、Prometheus、Blackbox Exporter、SNMP Exporter、Node Exporter、Grafana 等）均各自遵循其上游对应的开源协议（如 Apache-2.0、AGPL-3.0 等）。
