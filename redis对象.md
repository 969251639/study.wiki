redis使用对象来表示数据库中键和值，每次在库中创建一个键值对时，至少会创建两个对象，一个是键对象，一个是值对象  
其数据结构如下：  
```
typedof struct redisObject {
    //类型
    unsigned type:4;
    //编码
    unsigned encoding:4;
    //指向底层数据结构的指针
    void* ptr;
} robj;
```

**1. 类型**  
这个类型保存就是redis所支持的五种数据类型的一种  
REDIS_STRING  字符串对象   
REDIS_LIST    列表对象  
REDIS_HASH    哈希对象  
REDIS_SET     集合对象  
REDIS_ZSET    有序集合对象  

**2. 编码**    
对象ptr指针指向具体的底层数据结构的实现，而具体使用哪一种底层结构则有encoding属性决定，共8种   
REDIS_ENCODING_INT
REDIS_ENCODING_INT
