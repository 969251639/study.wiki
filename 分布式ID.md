分布式ID有很多种算法，比如常见的雪花算法，uuid等，这里使用基于数据库的flickr算法实现   

### 背景  
公司从2017年末转型到spring cloud的微服务架构开始，就肯定需要一个分布式的ID算法来支持多个微服务的id生成，经过调研，发现数据库的实现思路简单，功能强大，无需远端生成，只需远端申请，故自己实现了一套简单的分布式id生成方案   

### 实现思路   
新建一张表，用于记录号段的领取   
```
create table seq_gen (
    id 主键,
    host_ip  最后一次领取的主机ip
    service  业务 unique key
    start_seq  开始号段 default 1
    end_seq  结束号段
    step 步长
    desc 描述
    update_time 最后修改时间
)
```
其中规定，service为唯一索引，即一个业务只有一个号段，步长控制了号段的大小，比如A业务每次需要领1000个号段，那么    
第一次：start_seq=1，end_seq=1000，step=1000     
第二次：start_seq=1001，end_seq=2000，step=1000      
以此类推    
那么每次业务领取的时候都是通过一下的sql去查询   
```
select start_seq, end_seq from seq_gen where service=?;   
```
每次领取之后更新的sql   
```
update seq_gen set start_seq=end_seq+1, end_seq=end_seq+step where service=?;   
```

接下来解决并发很高的情况下如何防止机器漏拿和重复拿号段的问题：
因为领取和更新时两个sql，还有包括初始化时的插入，那么至少是两个sql的执行，如何保证高并发下的原子性呢？

lock住该业务即可：
```
begin;
if(update seq_gen set start_seq=end_seq+1, end_seq=end_seq+step where service=? == 0) {   
    insert into seq_gen values(...);
}
select start_seq, end_seq from seq_gen where service=?; 
commit;
```

lock性能由下面的双buffer解决；   

解决了原子性操作之后如何保证高可用呢？可用mysql的主从和拦截器来保证        
主从解决了基本的高可用，但如果出现主从同步延迟，且在这个过程中主库挂了，但号段已经申请到了，则有可能从库顶上去的时候发现号段重复，这时候入库的时候肯定会抛异常，捕获到该异常时重新申请号段，重复上面的插入操作，如何优雅的无侵入的捕获呢？只需要通过编写一个mybatis的拦截器即可（项目中用mybatis拦截器做ORM），然后将其id替换掉；另外需要注意的点是，由于该功能不能有延迟性，所以读写都走主库，不能读写分离     
![](https://note.youdao.com/yws/public/resource/49a3fec63b7797cbbf04dca955124a3b/xmlnote/9FDC56A381454B598E53DD45589D7AAE/3590)   

最后，需要解决申请号段的性能问题      