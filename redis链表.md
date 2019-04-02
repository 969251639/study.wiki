redis的链表是双向链表，其数据结构如下  
```
typedof struct listNode {
    struct listNode* prev;
    struct listNode* next;
    void* prev;
}
```

![](https://note.youdao.com/yws/public/resource/cffe37df65d0995c3aec9d012941235c/xmlnote/4277C04222A8471F9A853B5C0C053C63/1904)  

和其他语言的类似