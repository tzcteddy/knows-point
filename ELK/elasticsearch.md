## docker部署
```bash
docker run -d \
  --name es \
  -p 9200:9200 \
  -e discovery.type=single-node \
  -e xpack.security.enabled=false \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  -v es_data:/usr/share/elasticsearch/data \
  docker.elastic.co/elasticsearch/elasticsearch:9.6.0

```

## 重要提醒

- `--link` 旧特性，只适合单机测试；生产用自定义 bridge 网络
- 如果改成自定义网络，所有容器 `--network elk-net`，容器名互相通信
- 顺序：ES 先启动，等它就绪再启 Kibana、Logstash、Filebeat，不然连不上