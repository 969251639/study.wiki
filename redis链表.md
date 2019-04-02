redis的链表是双向链表，其数据结构如下  
```
typedof struct listNode {
    struct listNode* prev;
    struct listNode* next;
    void* prev;
}
```

![](https://note.youdao.com/yws/public/resource/cffe37df65d0995c3aec9d012941235c/xmlnote/A2536CB77B5649F9B40100BF204CB564/1900)   
