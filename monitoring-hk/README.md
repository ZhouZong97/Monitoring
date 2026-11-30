# 分部监控 Agent README


## 0. IP 地址说明

本文档中凡是出现类似以下占位内容的地方，都需要按实际环境替换：

```text
总部VictoriaMetrics实际IP
当前主设备实际IP
有线设备IP
香港网关实际IP
香港AC实际IP
香港iDRAC实际IP
```

说明：

```text
1. 总部 VictoriaMetrics 地址以总部实际部署地址为准。
2. 当前主设备实际IP 指香港当前这台无线 + SNMP + 中转设备的实际地址。
3. 有线设备IP 指后续新增有线探测设备的实际地址。
4. 香港网关、AC、iDRAC 地址均按现场真实地址填写。
5. 127.0.0.1 表示当前机器本机地址，不需要替换成实际业务 IP。
```

---

## 1. 总体架构

分部负责本地采集数据，并发送到总部 VictoriaMetrics。

当前香港设计：

```text
香港当前主设备
├── vmagent
│   ├── 采集无线 blackbox 探测
│   ├── 采集 Huawei AC/AP SNMP
│   ├── 采集 Dell iDRAC SNMP
│   ├── 接收后续有线探测设备 remote_write
│   └── 统一发送到总部 VictoriaMetrics
├── blackbox-exporter
├── snmp-exporter-huawei
├── snmp-exporter-dell
└── node-exporter
```

后续有线探测设备：

```text
香港有线探测设备
├── vmagent
│   └── remote_write 到香港当前主设备 vmagent:8429
├── blackbox-exporter
└── node-exporter
```

最终数据流：

```text
当前主设备：
无线探测 + SNMP → 本机 vmagent → 总部 VictoriaMetrics

后续有线设备：
有线探测 → 本机 vmagent → 当前主设备 vmagent:8429 → 总部 VictoriaMetrics
```

---

## 2. 目录结构

统一目录：

```bash
/opt/monitoring
```

当前主设备结构：

```text
/opt/monitoring/
├── docker-compose.yml
├── vmagent/
│   ├── conf/
│   │   ├── prometheus.yml
│   │   ├── hk_blackbox_targets.yml
│   │   ├── hk_huawei_ac.yml
│   │   └── hk_dell.yml
│   └── data/
├── blackbox-exporter/
│   └── conf/
│       └── blackbox.yml
└── snmp-exporter/
    └── conf/
        ├── snmp_huawei.yml
        └── snmp_idrac.yml
```

后续有线探测设备结构：

```text
/opt/monitoring/
├── docker-compose.yml
├── vmagent/
│   ├── conf/
│   │   ├── prometheus.yml
│   │   └── hk_blackbox_targets.yml
│   └── data/
└── blackbox-exporter/
    └── conf/
        └── blackbox.yml
```

---

## 3. 当前主设备服务说明

### vmagent

作用：

```text
采集本机指标
接收后续有线设备 remote_write
统一转发总部 VictoriaMetrics
```

监听端口：

```text
8429
```

配置：

```text
/opt/monitoring/vmagent/conf/prometheus.yml
```

缓存目录：

```text
/opt/monitoring/vmagent/data
```

注意：`vmagent/data` 只是缓存和队列，不是历史数据库。删除它不会删除总部已经收到的数据，但会丢失尚未发送成功的缓存。

---

### blackbox-exporter

作用：

```text
无线外网 HTTP / ICMP 探测
```

端口：

```text
9115
```

配置：

```text
/opt/monitoring/blackbox-exporter/conf/blackbox.yml
```

目标：

```text
/opt/monitoring/vmagent/conf/hk_blackbox_targets.yml
```

---

### snmp-exporter-huawei

作用：

```text
采集 Huawei AC/AP
```

端口：

```text
9117
```

配置：

```text
/opt/monitoring/snmp-exporter/conf/snmp_huawei.yml
```

目标：

```text
/opt/monitoring/vmagent/conf/hk_huawei_ac.yml
```

---

### snmp-exporter-dell

作用：

```text
采集 Dell iDRAC
```

端口：

```text
9116
```

配置：

```text
/opt/monitoring/snmp-exporter/conf/snmp_idrac.yml
```

目标：

```text
/opt/monitoring/vmagent/conf/hk_dell.yml
```

---

### node-exporter

作用：

```text
采集本机 CPU / 内存 / 磁盘 / 网络
```

端口：

```text
9100
```

---

## 4. 当前主设备部署

### 4.1 修改总部地址

编辑：

```bash
nano /opt/monitoring/docker-compose.yml
```

将：

```text
http://总部VictoriaMetrics实际IP:8428/api/v1/write
```

改成真实地址，例如，具体 IP 以实际为准：

```text
http://总部VictoriaMetrics实际IP:8428/api/v1/write
```

---

### 4.2 放置 SNMP 配置

需要放置：

```text
/opt/monitoring/snmp-exporter/conf/snmp_huawei.yml
/opt/monitoring/snmp-exporter/conf/snmp_idrac.yml
```

示例，具体 IP 以实际为准：

```bash
mkdir -p /opt/monitoring/snmp-exporter/conf

scp root@总部IP:/opt/monitoring/snmp-exporter/conf/snmp_huawei.yml /opt/monitoring/snmp-exporter/conf/
scp root@总部IP:/opt/monitoring/snmp-exporter/conf/snmp_idrac.yml /opt/monitoring/snmp-exporter/conf/
```

---

### 4.3 修改 AC 目标

```bash
nano /opt/monitoring/vmagent/conf/hk_huawei_ac.yml
```

示例，具体 IP 以实际为准：

```yaml
- targets:
    - 香港AC实际IP
  labels:
    device_name: "HK-AC-01"
    region: "HongKong"
    brand: "Huawei"
    role: "AC"
```

---

### 4.4 修改 Dell iDRAC 目标

```bash
nano /opt/monitoring/vmagent/conf/hk_dell.yml
```

示例，具体 IP 以实际为准：

```yaml
- targets:
    - 香港iDRAC实际IP
  labels:
    module: idrac_frupci,idrac_hardware,idrac_power,idrac_storage,idrac_system
    auth: idrac_auth
    brand: "Dell"
    role: "server"
    region: "HongKong"
    device_name: "HK-Dell-01"
```

---

### 4.5 修改无线探测目标

```bash
nano /opt/monitoring/vmagent/conf/hk_blackbox_targets.yml
```

高频示例，具体 IP 以实际为准：

```yaml
- targets:
    - 8.8.8.8
    - 1.1.1.1
  labels:
    module: icmp
    group: dns_servers
    region: HongKong
    net_type: wireless
    probe_freq: fast
```

低频示例，具体 IP 以实际为准：

```yaml
- targets:
    - https://www.baidu.com/
    - https://github.com/
    - https://www.google.com/
  labels:
    module: http_2xx
    group: web_sites
    region: HongKong
    net_type: wireless
    probe_freq: slow
```

---

## 5. 当前主设备启动

```bash
cd /opt/monitoring

mkdir -p vmagent/data
chown -R 65534:65534 vmagent/data

docker compose up -d
```

查看：

```bash
docker ps
```

日志：

```bash
docker logs -f vmagent-hk-main
docker logs -f blackbox-exporter
docker logs -f snmp-exporter-dell
docker logs -f snmp-exporter-huawei
docker logs -f node-exporter
```

---

## 6. 当前主设备验证

查看 targets：

```bash
curl http://127.0.0.1:8429/targets
```

应看到：

```text
blackbox_hk_wireless_fast
blackbox_hk_wireless_slow
dell_idrac
snmp_huawei_ac
node_exporter_hk_main
vmagent_hk_main
```

验证 blackbox：

```bash
curl 'http://127.0.0.1:9115/probe?target=8.8.8.8&module=icmp' | grep probe_success
curl 'http://127.0.0.1:9115/probe?target=https://www.baidu.com/&module=http_2xx' | grep probe_success
```

验证 Huawei AC：

```bash
curl 'http://127.0.0.1:9117/snmp?target=香港AC实际IP&module=huawei_airengine_9700&auth=public_v2' | head
```

验证 Dell iDRAC：

```bash
curl 'http://127.0.0.1:9116/snmp?target=香港iDRAC实际IP&module=idrac_system&auth=idrac_auth' | head
```

验证 remote_write：

```bash
curl -s http://127.0.0.1:8429/metrics | grep -i -E "pending|queue|remotewrite|failed"
```

重点看：

```text
vmagent_remotewrite_pending_data_bytes 0
vmagent_remotewrite_requests_total{status_code="2XX"} 持续增长
```

---

## 7. 后续有线探测设备

### 7.1 作用

```text
只做有线管理网探测
不采集 SNMP
不直接发送总部
remote_write 到当前主设备
```

### 7.2 修改 remote_write 地址

编辑有线设备：

```bash
nano /opt/monitoring/docker-compose.yml
```

将：

```text
http://当前主设备实际IP:8429/api/v1/write
```

改成当前主设备真实 IP，例如，具体 IP 以实际为准：

```text
http://当前主设备实际IP:8429/api/v1/write
```

### 7.3 当前主设备放行 8429

```bash
ufw allow from 有线设备IP to any port 8429 proto tcp
```

临时放行：

```bash
ufw allow 8429/tcp
```

验证：

```bash
curl http://当前主设备实际IP:8429/metrics | head
```

---

## 8. 有线探测目标示例

```yaml
# 高频 Ping：网关、AC、iDRAC、核心交换机
- targets:
    - 香港网关实际IP
    - 香港AC实际IP
    - 香港iDRAC实际IP
  labels:
    module: icmp
    group: hk_wired_core
    region: HongKong
    net_type: wired
    probe_freq: fast

# 低频 HTTP：内部系统
- targets:
    - https://www.baidu.com/
    - https://www.qq.com/
    - https://www.163.com/
  labels:
    module: http_2xx
    group: 内部网站
    region: HongKong
    net_type: wired
    probe_freq: slow
```

---

## 9. 有线设备启动

```bash
cd /opt/monitoring

mkdir -p vmagent/data
chown -R 65534:65534 vmagent/data

docker compose up -d
```

验证：

```bash
docker ps
curl http://127.0.0.1:8429/targets
curl http://当前主设备实际IP:8429/metrics | head
```

---

## 10. 总部验证分部数据

在总部 VictoriaMetrics 执行：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, job) (up)'
```

查看 blackbox：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, net_type, probe_freq) (probe_success)'
```

当前主设备应看到：

```text
HongKong / wireless / fast
HongKong / wireless / slow
```

有线设备上线后应看到：

```text
HongKong / wired / fast
HongKong / wired / slow
```

---

## 11. 路由说明

当前主设备：

```text
访问公网和总部 VictoriaMetrics 走无线
访问 AC / iDRAC 管理地址按实际路由走
```

验证：

```bash
ip route get 8.8.8.8
ip route get 总部VictoriaMetrics实际IP
ip route get 香港AC实际IP
ip route get 香港iDRAC实际IP
```

有线设备：

```text
访问管理网段走有线
访问当前主设备 8429 可达
```

验证：

```bash
ip route get 香港AC实际IP
ip route get 当前主设备实际IP
curl http://当前主设备实际IP:8429/metrics | head
```

---

## 12. 常见故障

### 本地有数据，总部没有

```bash
docker logs --since=5m vmagent-hk-main | grep -i -E "couldn't send|failed|refused|timeout|error"
cat /opt/monitoring/docker-compose.yml | grep remoteWrite.url
curl http://总部VictoriaMetrics实际IP:8428/health
```

### vmagent/data 是否能删除

可以，但会丢失未发送缓存。安全方式：

```bash
cd /opt/monitoring

docker compose stop vmagent
mv /opt/monitoring/vmagent/data /opt/monitoring/vmagent/data.bak.$(date +%F-%H%M%S)

mkdir -p /opt/monitoring/vmagent/data
chown -R 65534:65534 /opt/monitoring/vmagent/data

docker compose up -d vmagent
```

### Grafana 看不到香港

先在总部查：

```bash
curl -G 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=count by(region, net_type, probe_freq) (probe_success)'
```

如果能看到 `HongKong`，问题在 Grafana 数据源或变量。
