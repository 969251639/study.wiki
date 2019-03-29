### 1.  消费者设计
![](https://note.youdao.com/yws/public/resource/6f0ed7933423b4025711d9a0e6a480c3/xmlnote/EC89D750B883453EB075EA65810357F2/1618)

### 2. Consumer Group
同一 Consumer Group 中的多个 Consumer 实例，不同时消费同一个 partition，等效于队列模式。partition 内消息是有序的，Consumer 通过 pull 方式消费消息。Kafka 不删除已消费的消息对于 partition，顺序读写磁盘数据，以时间复杂度 O(1)方式提供消息持久化能力。