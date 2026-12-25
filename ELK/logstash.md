
先准备 pipeline 配置目录（本地）

``` bash
mkdir -p ~/logstash/pipeline
vim ~/logstash/pipeline/logstash.conf
```

写入内容
``` conf
input {
  beats {
    port => 5044
  }
}

filter {
  # 这里可以写 grok、date、mutate 解析
}

output {
  elasticsearch {
    hosts => ["http://es:9200"]
    index => "app-log-%{+YYYY.MM.dd}"
  }
}

```

启动

```
docker run -d \
  --name logstash \
  -p 5044:5044 \
  -v ~/logstash/pipeline:/usr/share/logstash/pipeline \
  --link es \
  docker.elastic.co/logstash/logstash:9.6.0

```

## 重要提醒

- `--link` 旧特性，只适合单机测试；生产用自定义 bridge 网络
- 如果改成自定义网络，所有容器 `--network elk-net`，容器名互相通信
- 顺序：ES 先启动，等它就绪再启 Kibana、Logstash、Filebeat，不然连不上