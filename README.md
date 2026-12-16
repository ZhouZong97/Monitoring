# 多办公点网络与基础设施统一监控方案

开箱即用的多办公点网络质量、华为无线 AC/AP 与 Dell 物理服务器统一监控部署包，包含 **上海总部（集中存储与展示）** 及 **香港、成都分部（本地采集与断网缓存回传）** 的全套配置与 Grafana 看板模板。

> 本项目整理自三地自用的运维监控落地配置（已脱敏），可直接按需修改使用。底层架构图、目录结构、标签规范、端口清单与 SNMP 指标生成教程见 [docs/TECHNICAL.md](docs/TECHNICAL.md)。

---

## 解决了什么问题

- **多地监控分散难排查**：把上海、香港、成都三个办公点的网站拨测、无线状态和物理服务器整合进同一套 Grafana，打开一个页面就能按地区切换、统一排查故障。
- **跨地区网络抖动容易丢数据**：如果从上海直接跨公网/专线采集香港、成都的设备，链路稍有波动就会丢包断档。本方案采用「**分部本地就近采集 + 本地硬盘先攒着 + 网络恢复自动补发**」方式，即使跨境链路临时抖动或中断，监控曲线也不会缺口。
- **支持低成本利旧部署**：全部基于 Docker Compose 运行，上海、香港跑在机房 PVE 虚拟机上；成都现场直接利旧一台闲置旧 Mac 笔记本同样稳定回传。

---

## 能监控什么

- **网站与 DNS 连通拨测**：支持常规 HTTP/HTTPS 站点、启用 Cloudflare 防护的站点及公共 DNS / 网关；区分有线/无线与高低频任务，看板直出可用性、Ping/HTTP 延迟、HTTP 状态码异常（排查 403/503）、DNS 解析耗时与 SSL 证书剩余有效期。
- **华为无线网络监控**：采集华为 AirEngine 9700 系列 AC 及下挂 AP、终端（STA）运行状态，展示 AC CPU/内存/温度/流量、在线终端趋势、AP 负载排行、终端信号强度（RSSI）以及单用户 AP 漫游轨迹。
- **Dell 服务器硬件监控**：通过 Dell iDRAC 采集物理机健康状态、电源与实时功耗、BIOS/固件、系统告警日志、风扇温度、内存、RAID 控制器与硬盘健康状态及硬件资产信息。

---

## 快速部署与使用

> 请提前安装 Docker 与 Docker Compose。Linux 主机建议拷贝至 `/opt/monitoring` 下运行；macOS 节点建议放在 `/Users/<用户名>/monitoring` 并在 Docker Desktop 授权共享目录。

### 1. 部署总部节点（上海 `monitoring-sh/`）

```bash
mkdir -p /opt/monitoring
cp -r monitoring-sh/* /opt/monitoring/
cd /opt/monitoring
```

按实际环境替换配置里的示例地址与密码：
- `prometheus/conf/blackbox_targets.yml`：替换为需要拨测的内外部网站与 DNS。
- `prometheus/conf/prometheus_dell.yml`、`prometheus_huawei_ac.yml`：填入实际的 Dell iDRAC 与华为 AC 管理 IP。
- `snmp-exporter/conf/snmp_idrac.yml`、`snmp_huawei.yml`：将占位团体字替换为实际的只读 SNMP 凭据。

启动并验证：

```bash
docker compose up -d
curl http://127.0.0.1:8428/health
curl 'http://127.0.0.1:9115/probe?target=https://www.baidu.com/&module=http_2xx' | grep probe_success
```

### 2. 部署分部节点（香港 `monitoring-hk/` / 成都 `monitoring-cd/`）

```bash
# 以香港分部为例
mkdir -p /opt/monitoring
cp -r monitoring-hk/* /opt/monitoring/
cd /opt/monitoring
```

修改两处关键配置后启动：
- `docker-compose.yml`：将回传地址 `-remoteWrite.url` 改为总部实际可达地址（`http://<总部IP>:8428/api/v1/write`）；成都 Mac 节点同步把挂载路径中的 `mac-user` 改为本机用户名。
- `vmagent/conf/` 与 `snmp-exporter/conf/`：填入分部本地拨测目标、AC/iDRAC 地址及真实 SNMP 凭据。

```bash
docker compose up -d
curl http://127.0.0.1:8429/targets
curl http://<总部IP>:8428/health
```

> 单节点详细排查与有线扩展节点接入说明，见各子目录下的 `README.md`。

### 3. 导入 Grafana 看板

1. 在 Grafana 添加 **Prometheus** 数据源，URL 填写总部查询地址：`http://<总部IP>:8428`。
2. 导入 `dashboards/` 下的 3 个面板文件并绑定该数据源：
   - `dashboards/Grafana-网站与DNS测速监控面板.json`
   - `dashboards/Grafana-无线网络监控.json`
   - `dashboards/Grafana-Dell服务器监控.json`

---

## 生产使用前替换清单

仓库开源前已清除员工姓名、设备 MAC、真实内网/业务域名及口令，正式部署前请确认替换：
1. 示例业务网址（默认使用百度、QQ、京东等公开网址占位）与内网示例 IP（`172.16.x.x`）。
2. 所有 `snmp-exporter/conf/*.yml` 中的 `snmp-password` 占位符。
3. 切勿将包含真实凭据的配置文件提交至公开代码仓库。

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源；所涉及的第三方组件镜像各自遵循其上游开源协议。
