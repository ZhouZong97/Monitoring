# Branch Monitoring Agent

> 本项目用于在分部 **macOS 设备上通过 Docker Desktop 运行监控采集组件**，并将采集到的数据统一推送到总部 VictoriaMetrics。
>
> 本文档中的 IP 地址、设备地址、用户名、目录路径、标签名称和目标地址均为当前示例或已有环境值。实际部署时必须以现场网络、设备配置和总部服务地址为准。

## GitLab 项目建议

建议 GitLab 项目使用以下名称：

```text
项目名称：Branch Monitoring Agent
项目路径：branch-monitoring-agent
```

这个名称不绑定成都、香港或某一台设备，后续可以在同一个仓库中维护多个分部配置，例如：

```text
branch-monitoring-agent/
├── README.md
├── common/
├── chengdu/
├── hongkong/
└── examples/
```

---

## 1. 项目说明

本方案是 **macOS + Docker Desktop** 的部署方式，不是原生 Linux Docker 部署。

需要特别注意：

1. macOS 上 Docker 实际运行在 Docker Desktop 的 Linux 虚拟机中。
2. 不建议直接使用 Linux 常见的 `network_mode: host`、`/:/host:ro,rslave` 等配置。
3. 容器之间应优先使用 Docker Compose 服务名通信。
4. 需要通过 `ports` 显式映射端口到 Mac 宿主机。
5. `node-exporter` 采集到的是 Docker Desktop Linux 虚拟机环境指标，不是完整的 macOS 宿主机指标。
6. 项目目录建议放在 `/Users/<实际用户名>/monitoring` 下，避免 Docker Desktop 文件共享限制。

本项目部署在成都分部 Mac 设备上，主要用于：

1. 通过 `blackbox-exporter` 探测内外部网站及网络连通性。
2. 通过 `snmp-exporter` 采集 Huawei AC/AP 指标。
3. 通过 `snmp-exporter` 采集 Dell iDRAC 指标。
4. 通过 `node-exporter` 采集 Docker Desktop Linux 虚拟机指标。
5. 由 `vmagent` 统一采集以上指标。
6. 通过 `remote_write` 将数据推送到总部 VictoriaMetrics。

数据链路：

```text
成都 Mac
  ├─ blackbox-exporter
  ├─ snmp-exporter-huawei
  ├─ snmp-exporter-dell
  ├─ node-exporter
  └─ vmagent
        ↓ remote_write
总部 VictoriaMetrics
        ↓
Grafana
```

---

## 2. 环境参数说明

以下参数必须按实际环境确认后修改：

| 参数 | 文档示例 | 实际部署要求 |
|---|---|---|
| Mac 用户名 | `mac-user` | 替换为实际 macOS 用户名 |
| 项目目录 | `/Users/mac-user/monitoring` | 替换为实际项目目录 |
| 总部 VictoriaMetrics | `172.16.29.244:8428` | 替换为总部实际地址 |
| 成都 AC 地址 | `172.16.36.254` | 替换为成都实际设备地址 |
| 地区标签 | `ChengDu` | 必须与 Grafana 面板变量一致 |
| relay 标签 | `cd-main-wireless-snmp-relay-agent` | 可按实际命名规范调整 |
| Mac 本机 IP | 例如 `172.16.38.74` | 以现场实际 IP 为准 |

文档中的命令和配置示例不应被视为所有环境通用值，部署前应逐项核对。

---

## 3. 项目目录

主目录示例：

```text
/Users/mac-user/monitoring
```

> `mac-user` 为示例用户名，实际部署时替换为真实 macOS 用户名。

建议目录结构：

```text
/Users/mac-user/monitoring
├── docker-compose.yml
├── README.md
├── blackbox-exporter
│   └── conf
│       └── blackbox.yml
├── snmp-exporter
│   └── conf
│       ├── snmp_huawei.yml
│       └── snmp_idrac.yml
└── vmagent
    ├── conf
    │   └── prometheus.yml
    └── data
```

确认目录：

```bash
find /Users/mac-user/monitoring -maxdepth 3 -type f
```

---

## 4. Docker Compose 服务

当前主要服务及端口：

| 服务 | 容器名 | 端口 | 用途 |
|---|---|---:|---|
| vmagent | vmagent-cd-main | 8429 | 指标采集和转发 |
| blackbox-exporter | blackbox-exporter | 9115 | HTTP、HTTPS、ICMP 探测 |
| snmp-exporter-dell | snmp-exporter-dell | 9116 | Dell iDRAC SNMP |
| snmp-exporter-huawei | snmp-exporter-huawei | 9117 | Huawei AC/AP SNMP |
| node-exporter | node-exporter | 9100 | Docker Desktop Linux 环境指标 |

启动：

```bash
cd /Users/mac-user/monitoring
docker-compose up -d
```

停止：

```bash
docker-compose down
```

查看状态：

```bash
docker-compose ps
```

查看全部日志：

```bash
docker-compose logs --tail 100
```

查看 vmagent 日志：

```bash
docker logs --tail 100 vmagent-cd-main
```

---

## 5. macOS Docker 网络注意事项

在 macOS Docker Desktop 中，不建议依赖：

```yaml
network_mode: host
```

建议在 `docker-compose.yml` 中使用明确的端口映射：

```yaml
ports:
  - "8429:8429"
```

容器之间访问时，不要使用其他容器的：

```text
127.0.0.1
```

因为容器内的 `127.0.0.1` 只代表当前容器本身。

正确对应关系：

```text
127.0.0.1:9115 → blackbox-exporter:9115
127.0.0.1:9116 → snmp-exporter-dell:9116
127.0.0.1:9117 → snmp-exporter-huawei:9117
127.0.0.1:9100 → node-exporter:9100
```

vmagent 采集自己时，可以保留：

```text
127.0.0.1:8429
```

---

## 6. prometheus.yml 地址要求

Blackbox Exporter：

```yaml
replacement: blackbox-exporter:9115
```

Huawei SNMP Exporter：

```yaml
replacement: snmp-exporter-huawei:9117
```

Dell SNMP Exporter：

```yaml
replacement: snmp-exporter-dell:9116
```

Node Exporter：

```yaml
static_configs:
  - targets:
      - node-exporter:9100
```

vmagent 自身：

```yaml
static_configs:
  - targets:
      - 127.0.0.1:8429
```

快速检查：

```bash
grep -nE '127\.0\.0\.1|9115|9116|9117|9100|8429' \
  /Users/mac-user/monitoring/vmagent/conf/prometheus.yml
```

---

## 7. 成都标签规范

地区标签统一使用：

```text
region="ChengDu"
```

建议的中转标签：

```text
relay="cd-main-wireless-snmp-relay-agent"
```

建议暂时不要随意增加会影响现有 Grafana 面板查询的标签。

vmagent 推荐保留：

```yaml
- "-remoteWrite.label=relay=cd-main-wireless-snmp-relay-agent"
```

地区标签建议放在 `prometheus.yml` 各采集任务的 `labels` 中，例如：

```yaml
labels:
  region: ChengDu
```

---

## 8. 本地验证

### 7.1 检查容器是否运行

```bash
docker-compose ps
```

所有服务应为：

```text
Up
```

### 7.2 检查宿主机端口

```bash
curl -s http://127.0.0.1:8429/metrics | head
curl -s http://127.0.0.1:9115/metrics | head
curl -s http://127.0.0.1:9116/metrics | head
curl -s http://127.0.0.1:9117/metrics | head
curl -s http://127.0.0.1:9100/metrics | head
```

### 7.3 检查 vmagent targets

浏览器访问：

```text
http://127.0.0.1:8429/targets
```

命令行检查：

```bash
curl -s http://127.0.0.1:8429/targets |
grep -E 'job=|state=|error='
```

正常应看到：

```text
state=up
```

常见异常：

```text
dial tcp4 127.0.0.1:9115: connect: connection refused
```

说明 `prometheus.yml` 错误地使用了 `127.0.0.1` 访问其他容器。

### 7.4 检查容器间通信

```bash
docker exec vmagent-cd-main wget -qO- \
  http://blackbox-exporter:9115/metrics | head
```

```bash
docker exec vmagent-cd-main wget -qO- \
  http://snmp-exporter-huawei:9117/metrics | head
```

```bash
docker exec vmagent-cd-main wget -qO- \
  http://snmp-exporter-dell:9116/metrics | head
```

```bash
docker exec vmagent-cd-main wget -qO- \
  http://node-exporter:9100/metrics | head
```

---

## 9. 验证是否推送到总部

总部 VictoriaMetrics 地址示例：

```text
http://172.16.29.244:8428
```

> 该地址必须以总部实际 VictoriaMetrics 地址为准。

先在成都 Mac 测试网络：

```bash
curl -v --connect-timeout 5 \
  http://172.16.29.244:8428/health
```

正常应返回：

```text
OK
```

检查 vmagent 是否有发送异常：

```bash
docker logs --since 10m vmagent-cd-main 2>&1 |
grep -Ei 'remote|retry|error|failed|timeout|cannot send'
```

检查 remote_write 指标：

```bash
curl -s http://127.0.0.1:8429/metrics |
grep -Ei 'remotewrite|remote_write'
```

---

## 10. 在总部 VictoriaMetrics 查询成都数据

在总部服务器执行：

```bash
curl -sG 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region,job) (up{region="ChengDu"})'
```

查询成都全部 `up` 指标：

```bash
curl -sG 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=up{region="ChengDu"}'
```

查询成都 relay：

```bash
curl -sG 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region,job,relay) ({relay="cd-main-wireless-snmp-relay-agent"})'
```

Grafana Explore 中可查询：

```promql
up{region="ChengDu"}
```

或者：

```promql
count by(job, region) (
  up{region="ChengDu"}
)
```

有结果表示：

```text
成都采集成功
→ vmagent remote_write 成功
→ 总部 VictoriaMetrics 已收到数据
```

---

## 11. 配置变更后重新加载

vmagent 当前配置了：

```text
-promscrape.configCheckInterval=30s
```

因此修改 `prometheus.yml` 后，一般会在 30 秒内自动加载。

也可以手动重启：

```bash
cd /Users/mac-user/monitoring
docker-compose restart vmagent
```

修改 Docker Compose 的端口、挂载或网络配置后，必须重建：

```bash
docker-compose down
docker-compose up -d
```

单纯执行：

```bash
docker-compose restart
```

不会更新端口映射和挂载配置。

---

## 12. 常见问题

### 11.1 vmagent 无法读取 prometheus.yml

报错：

```text
open /etc/vmagent/prometheus.yml: no such file or directory
```

检查宿主机文件：

```bash
ls -lah \
  /Users/mac-user/monitoring/vmagent/conf/prometheus.yml
```

检查 Compose 挂载：

```yaml
volumes:
  - /Users/mac-user/monitoring/vmagent/conf:/etc/vmagent:ro
```

### 11.2 vmagent 数据目录没有权限

报错：

```text
cannot create directory:
mkdir /vmagent-data/persistent-queue:
permission denied
```

处理：

```bash
mkdir -p /Users/mac-user/monitoring/vmagent/data
chmod -R 777 /Users/mac-user/monitoring/vmagent/data
```

之后重建：

```bash
docker-compose up -d --force-recreate vmagent
```

### 11.3 Docker Desktop 拒绝目录挂载

报错：

```text
mounts denied
```

建议将项目放在：

```text
/Users/mac-user/monitoring
```

并在 Docker Desktop 中确认：

```text
Settings
→ Resources
→ File Sharing
```

已允许访问 `/Users/mac-user`。

### 11.4 所有本地端口均无法访问

检查 Compose 是否配置：

```yaml
ports:
  - "8429:8429"
```

并确认没有继续依赖不适合当前环境的：

```yaml
network_mode: host
```

### 11.5 targets 中只有 vmagent 自己 UP

如果：

```text
vmagent_cd_main (1/1 up)
```

但其他任务都是：

```text
connection refused
```

检查 `prometheus.yml` 是否仍使用：

```text
127.0.0.1:9115
127.0.0.1:9116
127.0.0.1:9117
127.0.0.1:9100
```

这些地址必须改成 Compose 服务名。

---

## 13. 常用排查命令

```bash
cd /Users/mac-user/monitoring
```

```bash
docker-compose ps
```

```bash
docker-compose logs --tail 100
```

```bash
docker logs --tail 100 vmagent-cd-main
```

```bash
curl -s http://127.0.0.1:8429/targets |
grep -E 'job=|state=|error='
```

```bash
grep -nE '127\.0\.0\.1|9115|9116|9117|9100|8429|region' \
  vmagent/conf/prometheus.yml
```

```bash
curl -s http://127.0.0.1:8429/metrics |
grep -Ei 'remotewrite|remote_write'
```

```bash
curl -v --connect-timeout 5 \
  http://172.16.29.244:8428/health
```

---

## 14. 维护建议

1. 修改配置前先备份：

```bash
cp vmagent/conf/prometheus.yml \
   vmagent/conf/prometheus.yml.bak
```

2. 不要随意改变以下标签的大小写：

```text
ChengDu
HongKong
ShangHai
```

3. 不要在 vmagent 容器中使用 `127.0.0.1` 访问其他容器。

4. 修改网络、端口或挂载后使用：

```bash
docker-compose down
docker-compose up -d
```

5. 排查顺序建议：

```text
容器状态
→ 宿主机端口
→ vmagent /targets
→ 容器间通信
→ remote_write 日志
→ 总部 VictoriaMetrics 查询
→ Grafana 面板
```
