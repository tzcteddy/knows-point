Filebeat 两种方式：

- 方式 A：跑在容器里（适合测试，挂载主机日志需要注意权限）
- 方式 B：直接装在宿主机，生产更常用

示例容器版 filebeat：
先写配置 `~/filebeat/filebeat.yml`

```yml
filebeat.inputs:
  - type: filestream
    paths:
      - /var/log/*.log

output.logstash:
  hosts: ["logstash:5044"]

```

启动
```bash
docker run -d \
  --name filebeat \
  -v ~/filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml \
  -v /var/log:/var/log:ro \
  --link logstash \
  docker.elastic.co/beats/filebeat:9.6.0

```

## 重要提醒

- `--link` 旧特性，只适合单机测试；生产用自定义 bridge 网络
- 如果改成自定义网络，所有容器 `--network elk-net`，容器名互相通信
- 顺序：ES 先启动，等它就绪再启 Kibana、Logstash、Filebeat，不然连不上