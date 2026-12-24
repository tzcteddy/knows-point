## Kafka 的基本术语
消息：Kafka 中的数据单元被称为`消息`，也被称为记录，可以把它看作数据库表中某一行的记录。

批次：为了提高效率， 消息会`分批次`写入 Kafka，批次就代指的是一组消息。

主题：消息的种类称为 `主题`（Topic）,可以说一个主题代表了一类消息。相当于是对消息进行分类。主题就像是数据库中的表。

分区：主题可以被分为若干个分区（partition），同一个主题中的分区可以不在一个机器上，有可能会部署在多个机器上，由此来实现 kafka 的`伸缩性`，单一主题中的分区有序，但是无法保证主题中所有的分区有序

生产者：向主题发布消息的客户端应用程序称为 `生产者`（Producer），生产者用于持续不断的向某个主题发送消息。

消费者：订阅主题消息的客户端程序称为`消费者`（Consumer），消费者用于处理生产者产生的消息。

消费者群组：生产者与消费者的关系就如同餐厅中的厨师和顾客之间的关系一样，一个厨师对应多个顾客，也就是一个生产者对应多个消费者，`消费者群组`（Consumer Group）指的就是由一个或多个消费者组成的群体。

## 安装方式
### brew 
```bash
#安装
brew install kafka
#启动
brew services start kafka
#停止
brew services stop kafka
```
### docker
```bash
docker run -d \
  --name kafka \
  -p 9092:9092 \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  apache/kafka:latest

```
>  新版注意：KRaft（尤其是 4.x）强制要求 `controller.listener.names`
```bash
docker run -d \
  --name kafka \
  -p 9092:9092 \
  -p 9093:9093 \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  apache/kafka:latest
```

验证

```bash
docker exec -it kafka bash
# 容器内

/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic test --partitions 1 --replication-factor 1

/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list

#输出test
```


- 如果**卡住、无输出**：Kafka 进程没正常监听、KRaft 没选主、监听 /advertised 不匹配。
- 如果**空白输出（没有报错，也没有 topic）**：代表连通成功，只是目前还没有任何 topic，属于正常。


发送一条消息
```bash
# 生产者
/opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test
```

回车输入任意内容

新开一个容器终端消费：

```bash
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning

```

## node案例

 > 补充：node-rdkafka：性能更高，适合高吞吐，但是要系统装依赖，安装更容易报错，一般业务开发不需要。

生产者

```js
const { Kafka } = require('kafkajs')

const kafka = new Kafka({
  clientId: 'node-demo',
  brokers: ['localhost:9092'] // 你的 kafka 地址
})

const producer = kafka.producer()

const run = async () => {
  await producer.connect()
  await producer.send({
    topic: 'test',
    messages: [
      { value: 'hello from node kafka' }
    ]
  })
  console.log('发送成功')
  await producer.disconnect()
}

run().catch(console.error)
```

消费者

```js
const { Kafka } = require('kafkajs')

const kafka = new Kafka({
  clientId: 'node-demo',
  brokers: ['localhost:9092']
})

const consumer = kafka.consumer({ groupId: 'test-group' })

const run = async () => {
  await consumer.connect()
  await consumer.subscribe({ topic: 'test', fromBeginning: true })

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      console.log({
        value: message.value.toString()
      })
    }
  })
}

run().catch(console.error)
```

## 参考内容
- [学习 Kafka 入门知识看这一篇就够了！（万字长文）](https://cloud.tencent.com/developer/article/1547380)