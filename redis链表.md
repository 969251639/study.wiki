redis的链表是双向链表，其数据结构如下  
```
typedof struct listNode {
    struct listNode* prev;
    struct listNode* next;
    void* prev;
}
```

![](https://note.youdao.com/yws/public/resource/cffe37df65d0995c3aec9d012941235c/xmlnote/DAE658EDB7E74EF6886D811041F07174/1902)
