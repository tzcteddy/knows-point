> 重要提醒:顺序：ES 先启动，等它就绪再启 Kibana、Logstash、Filebeat，不然连不上

### 1. 先创建独立网络

```bash
docker network create elk-net
```

### 2. 启动 Elasticsearch

``` bash
# 设置系统内核参数，ES 要求，临时生效，重启机器失效
# 生产要写到 /etc/sysctl.conf 持久化
sysctl -w vm.max_map_count=262144

# -------------------------- Elasticsearch --------------------------
docker run -d 
  --name es                 # 容器名称，后面其他容器通过这个名字访问
  --network elk-net         # 加入刚才创建的 elk-net 网络
  -p 9200:9200              # 端口映射：宿主机9200 -> 容器内9200（ES http 端口）
  -e discovery.type=single-node  # 单节点模式，不组建集群
  -e xpack.security.enabled=false  # 关闭安全认证，仅测试用，生产不要这么写
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g"  # JVM 堆内存，最小1G、最大1G，ES 堆建议不超物理内存一半
  -v es_data:/usr/share/elasticsearch/data  # 挂载 volume 持久化 ES 数据，删除容器数据不丢
  docker.elastic.co/elasticsearch/elasticsearch:9.6.0 # 镜像:版本，保持和其他组件版本一致
```

验证：`curl http://127.0.0.1:9200`

### 3. 启动 Kibana

```bash
# -------------------------- Kibana --------------------------
docker run -d 
  --name kibana             # 容器名
  --network elk-net         # 加入 elk 私有网络
  -p 5601:5601              # 端口映射：宿主机5601 -> 容器内5601，kibana web 访问端口
  -e ELASTICSEARCH_HOSTS=http://es:9200  # 配置 kibana 连接 ES，es 是容器域名
  docker.elastic.co/kibana/kibana:9.6.0
```

访问：`http://localhost:5601`

### 4. 启动 Logstash

准备目录和配置

``` bash
# -------------------------- Logstash --------------------------
# 先创建本地目录存放 pipeline 配置文件
mkdir -p ~/logstash/pipeline
# 编辑 logstash.conf
vim ~/logstash/pipeline/logstash.conf
```

```ruby
input {
  beats {
    port => 5044   # 监听 beats 输入端口，filebeat 往这个端口发数据
  }
}

filter {
  # 这里写解析逻辑：grok、date、mutate、drop 等清洗日志
}

output {
  elasticsearch {
    hosts => ["http://es:9200"]  # 输出到 elasticsearch
    index => "app-log-%{+YYYY.MM.dd}" # 索引名称，按日期自动生成
  }
}
```

启动：

```bash
# logstash 启动命令
docker run -d 
  --name logstash           # 容器名称
  --network elk-net         # 加入私有网络
  -p 5044:5044              # 端口映射，接收 filebeat 的 beats 协议数据
  -v ~/logstash/pipeline:/usr/share/logstash/pipeline  # 挂载本地 pipeline 目录，自定义清洗规则
  docker.elastic.co/logstash/logstash:9.6.0
```

### 5. 启动 Filebeat

```bash
mkdir -p ~/filebeat
vim ~/filebeat/filebeat.yml
```

```yml
filebeat.inputs:
  - type: filestream       # 采集文件流（新版替代 log）
    paths:
      - /var/log/*.log     # 要采集的日志文件路径，容器内路径

output.logstash:
  hosts: ["logstash:5044"] # 输出到 logstash，logstash 是容器域名
```

```bash
# filebeat 启动命令
docker run -d 
  --name filebeat           # 容器名称
  --network elk-net         # 加入 elk 网络
  -v ~/filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml  # 挂载自定义配置文件
  -v /var/log:/var/log:ro   # 挂载宿主机日志目录，ro = read-only 只读，防止误写
  docker.elastic.co/beats/filebeat:9.6.0
```

### 查看日志

```bash
# 查看容器日志，-f 实时跟踪
docker logs -f es
docker logs -f kibana
docker logs -f logstash
docker logs -f filebeat
```

### 清理

```bash
# 清理全套
docker rm -f es kibana logstash filebeat # 强制删除容器
docker volume rm es_data                 # 删除 ES 数据卷
docker network rm elk-net                # 删除自定义网络
```