# 总部监控平台 README


## 0. IP 地址说明

本文档中凡是出现类似以下占位内容的地方，都需要按实际环境替换：

```text
总部IP
总部VictoriaMetrics实际IP
总部IP
```

说明：

```text
1. 总部 VictoriaMetrics 的地址以实际部署地址为准。
2. Grafana 数据源 URL 以实际可访问的 VictoriaMetrics 地址为准。
3. 分部 remote_write 地址以实际网络可达地址为准。
4. 127.0.0.1 表示当前机器本机地址，不需要替换成实际业务 IP。
```

---

## 1. 总体架构

总部负责统一接收、存储和展示各地区监控数据。

当前设计：

```text
总部
├── VictoriaMetrics       # 统一存储上海、香港、后续成都等数据
├── Prometheus            # 采集上海本地数据，并 remote_write 到 VictoriaMetrics
├── Grafana               # 统一展示 VictoriaMetrics 数据
├── blackbox-exporter     # 上海本地网络探测
└── snmp-exporter
    ├── Dell iDRAC: 9116
    └── Huawei AC/AP: 9117
```

数据流：

```text
上海 Prometheus  →  总部 VictoriaMetrics  →  Grafana
香港 vmagent     →  总部 VictoriaMetrics  →  Grafana
```

总部长期历史数据以 VictoriaMetrics 为准。

---

## 2. 目录结构

统一目录：

```bash
/opt/monitoring
```

推荐结构：

```text
/opt/monitoring/
├── docker-compose.yml
├── prometheus/
│   ├── conf/
│   │   ├── prometheus.yml
│   │   ├── prometheus_dell.yml
│   │   ├── prometheus_huawei_ac.yml
│   │   └── blackbox_targets.yml
│   └── data/
├── victoria-metrics/
│   └── data/
├── blackbox-exporter/
│   └── conf/
│       └── blackbox.yml
└── snmp-exporter/
    └── conf/
        ├── snmp_huawei.yml
        └── snmp_idrac.yml
```

---

## 3. 服务说明

### VictoriaMetrics

作用：

```text
统一接收 remote_write 数据
长期保存监控历史数据
提供 Prometheus 兼容查询接口给 Grafana
```

访问地址：

```text
http://总部VictoriaMetrics实际IP:8428
```

remote_write 地址：

```text
http://总部VictoriaMetrics实际IP:8428/api/v1/write
```

健康检查：

```bash
curl http://127.0.0.1:8428/health
```

正常返回：

```text
OK
```

数据目录：

```text
/opt/monitoring/victoria-metrics/data
```

注意：这个目录是长期历史数据目录，不要随意删除。

---

### Prometheus

作用：

```text
采集上海本地数据
将数据 remote_write 到 VictoriaMetrics
保留短期本地 TSDB
```

配置文件：

```text
/opt/monitoring/prometheus/conf/prometheus.yml
```

数据目录：

```text
/opt/monitoring/prometheus/data
```

示例 remote_write：

```yaml
remote_write:
  - url: "http://127.0.0.1:8428/api/v1/write"
    queue_config:
      capacity: 10000
      max_samples_per_send: 5000
      batch_send_deadline: 5s
      min_shards: 1
      max_shards: 10
```

---

### Grafana

Grafana 数据源建议统一指向 VictoriaMetrics。

数据源类型：

```text
Prometheus
```

URL：

```text
http://总部VictoriaMetrics实际IP:8428
```

注意：VictoriaMetrics 兼容 Prometheus 查询接口，所以 Grafana 中仍然选择 Prometheus 类型。

---

### SNMP Exporter

当前使用两个 SNMP exporter：

```text
Dell iDRAC:
  端口：9116
  配置：/opt/monitoring/snmp-exporter/conf/snmp_idrac.yml

Huawei AC/AP:
  端口：9117
  配置：/opt/monitoring/snmp-exporter/conf/snmp_huawei.yml
```

验证：

```bash
curl http://127.0.0.1:9116/metrics | head
curl http://127.0.0.1:9117/metrics | head
```

---

### Blackbox Exporter

配置文件：

```text
/opt/monitoring/blackbox-exporter/conf/blackbox.yml
```

验证：

```bash
curl http://127.0.0.1:9115/metrics | head
curl 'http://127.0.0.1:9115/probe?target=https://www.baidu.com/&module=http_2xx' | grep probe_success
```

---

## 4. 标签规范

地区标签统一：

```text
ShangHai
HongKong
ChengDu
```

建议新标签：

```text
region      地区
net_type    wired / wireless
probe_freq  fast / slow
group       分组，例如 web_sites / dns_servers / 内部网站
agent       数据来源 agent
relay       中转 agent
```

历史中可能存在旧标签：

```text
net_type="有线"
net_type="无线"
net_type="国际"
net_type="外部"
```

后续建议逐步统一为英文标签。

---

## 5. 启动与维护

启动：

```bash
cd /opt/monitoring
docker compose up -d
```

查看容器：

```bash
docker ps
```

查看日志：

```bash
docker logs -f victoria-metrics
docker logs -f prometheus
docker logs -f blackbox-exporter
docker logs -f snmp-exporter-dell
docker logs -f snmp-exporter-huawei
```

重启单个服务：

```bash
docker compose restart prometheus
docker compose restart victoria-metrics
docker compose restart blackbox-exporter
docker compose restart snmp-exporter-dell
docker compose restart snmp-exporter-huawei
```

---

## 6. 常用验证命令

查询所有地区：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, job) (up)'
```

查询 blackbox：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, net_type, probe_freq) (probe_success)'
```

查询香港：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, job) (up{region="HongKong"})'
```

查询上海：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, job) (up{region="ShangHai"})'
```

---

## 7. Grafana 面板变量建议

黑盒面板建议变量：

```text
region
net_type
probe_freq
group
target
```

`net_type` 推荐 Custom：

```text
有线 : wired|有线, 无线 : wireless|无线
```

`probe_freq` 推荐 Custom：

```text
高频 : fast, 低频 : slow
```

并开启 Include All。

---

## 8. 数据目录说明

不要随意删除：

```text
/opt/monitoring/victoria-metrics/data
```

这是总部长期历史库。

Prometheus 本地目录：

```text
/opt/monitoring/prometheus/data
```

如果数据已 remote_write 到 VictoriaMetrics，删除 Prometheus 本地数据不会影响 VM 中已有历史数据，但会丢失 Prometheus 本地历史。

---

## 9. 常见故障

### Grafana 看不到香港

先在总部查：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, job) (up)'
```

如果能看到 `HongKong`，说明数据已入库，问题在 Grafana 数据源或变量。

### VictoriaMetrics 端口不通

```bash
ss -lntp | grep 8428
docker ps | grep victoria
docker logs --tail=100 victoria-metrics
```

### 分部 remote_write 被拒绝

检查：

```text
1. 总部 VictoriaMetrics 是否正常运行
2. 总部 8428 端口是否监听
3. 防火墙是否放行
4. 分部 remoteWrite.url 是否正确
```
