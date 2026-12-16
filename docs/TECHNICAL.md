# 多办公点监控技术架构与维护文档

本文档归档了本监控方案的整体数据流架构、目录结构、统一标签规范、端口清单以及 SNMP MIB 配置文件生成方法。日常使用与快速部署请回到根目录 [README.md](../README.md)。

---

## 1. 整体架构与数据流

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

## 2. 仓库目录结构

```text
.
├── README.md                                  # 项目说明与快速部署指南
├── docs/TECHNICAL.md                          # 本技术文档（架构、标签、端口与 MIB 生成）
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

## 3. 统一标签规范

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

## 4. 端口清单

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

## 5. SNMP 配置文件生成说明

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
