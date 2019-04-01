**功能说明  **
show profile 和 show profiles 语句可以展示当前会话(退出session后,profiling重置为0) 中执行语句的资源使用情况.  
Profiling 功能由MySQL会话变量 : profiling控制,默认是OFF.关闭状态.  
select @@profiling;  
show variables like ‘%profil%’;  
通过以上两个语句均可以查看 当前session是否打开了profile功能.  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/BC2AD003254F4020A72070A52FD267DF/176)

Profiling 信息收集依赖于调用 系统方法 getrusage().因此Windows系统不适用.  
另外Profiling是针对进程(process)而非线程(threads),因此运行在服务器上的其他服务进程可能会影响分析结果.  

**语句使用  **
show profiles :列表,显示最近发送到服务器上执行的语句的资源使用情况.显示的记录数由变量:profiling_history_size 控制,默认15条.  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/22452CA5075C4FB69D0F9FE20C766E2C/178)

show profile: 展示最近一条语句执行的详细资源占用信息,默认显示 Status和Duration两列.
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/9E4049EE7E95468D86E5423EA38D2A3A/181)

show profile 还可根据 show profiles 列表中的 Query_ID ,选择显示某条记录的性能分析信息.  

SHOW PROFILE [type [, type] ... ]
    [FOR QUERY n]
    [LIMIT row_count [OFFSET offset]]

type:
    ALL
  | BLOCK IO
  | CONTEXT SWITCHES
  | CPU
  | IPC
  | MEMORY
  | PAGE FAULTS
  | SOURCE
  | SWAPS

**举例**
1. 查看是否打开了性能分析功能  
select @@profiling;  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/52879A82AE804FFF940E215D03CA1547/179)

2. 打开 profiling 功能  
set profiling=1;
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/E7C9A369337547F1938A21B6D1080840/182)

3. 执行sql语句  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/CCA5EF61E7ED4C31BA736C45C3998059/180)

4. 执行 show profiles 查看分析列表  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/DB23B105BB7F493687D19295221FE64F/174)

5. 查询第二条语句的执行情况  
show profile for query 2;  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/5345D8A655EE4638B8C77DFE723A7B7E/175)

可指定资源类型查询  
show profile cpu,swaps for query 2;  
![](https://note.youdao.com/yws/public/resource/3f6ba4f9237cbaea880509ceb77d3ddb/xmlnote/A981B392D4BA45319BB863F498E6C72A/177) 