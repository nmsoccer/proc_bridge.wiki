# 监控管理
proc_bridge为管理和监控整个系统的运行状况提供了一个终端管理工具manager

### 配置
管理终端的地址在前面的"配置"一节已经介绍过，每个proc_bridge系统最少需配置一个manager的地址，最多可以配置1000个.以demo/cfg_template为例:  
```
[MANAGER_ADDR]
#127.0.0.1:10000; 127.0.0.1:10001; 127.0.0.1:10002;
127.0.0.1:10000; 127.0.0.1:10001
[/MANAGER_ADDR]
```  
这里配置了两个管理端地址

### 运行
在编译生成的二进制文件manager目录中执行:
./manager -i 1 -N <name_space> 默认的管理端id是1，如果有多个的话依次递增；<name_space>是配置文件里定义的命名空间。如下所示:
```
./manager -i 1 -N cfg_template
####################################################
#                                                  #
#                                                  #
              __carrier_manager__-0
#                                                  #
#                                                  #
###################################################
+--------CMD LIST--------+
【PING】 <proc_name> ping to check 
【STAT】 <proc_name>[*] get status of <proc_name>[*]
【PROB-CONN】 <proc_name>[*] show probable connection problems  of <proc_name>[*]
【PROB-SYS】 <proc_name>[*] show probable sys problems  of <proc_name>[*]
【PROB-ANY】 <proc_name>[*] show all probable problems of net or sys of <proc_name>[*]
【ROUTE】 <src_proc_name> <dst_proc_name>[*] show bridge route from src to dst* and recv-data if exists
【SET-LOG-DEGREE】 <proc_name>[*] <degree> reset log-degree of <proc_name>[*]
  degree: [0]:second(default) [1]:milli-sec [2]:micro-sec [3]:nano-sec
【SET-LOG-LEVEL】 <proc_name>[*] <level> reset log-level of <proc_name>[*]
  level: [0]:info(default) [1]:verbose [2]:err [3]:fatal
【EXIT】 exit manager tool
+--------------------------+
```
### 命令
为了方便使用，管理端都使用<proc_name>(节点名)来代替<proc_id>作为参数。因为它们对于lower层都是唯一的，这样的好处是使得指令的效果更加直观，而且可以使用限定的通配符。  
下面依次介绍管理端的各命令细则    
* **【PING】 <proc_name>**  
该命令用来检查某个进程的运行状况是否正常，同时返回RTT的耗时
```
PING db_serv-1
==========================
【PING db_serv-1】
==========================
PONG
----1ms

...

PING db_serv-0
==========================
【PING db_serv-0】
==========================
No Result Found!  Please check!

...
//我们先使用python ./bridge_build.py -S db_serv-1将db_serv-1停掉,然后PING之
PING db_serv-1
==========================
【PING db_serv-1】
==========================
Not Connect!  Please check!
```
* **【STAT】<proc_name>[\*]**  
该命令用来获得节点<proc_name>[\*]的详细状态信息。这里的<proc_name>允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。如果使用STAT *则查询所有节点信息
```
STAT logic_serv-1
==========================
【STAT logic_serv-1】
==========================
----------[1]----------
<FLAG>               valid
<UPDATE>             2019-03-26 22:17:56
<PROC>               logic_serv-1:1601
<ADDR>               127.0.0.1:10083
<MY-CONNECT>         connected
<RUN>
*started:2019-03-26 22:14:56
*reload config file:2019-03-26 22:17:54 result:success
*ERROR:upper process may not run:2019-03-26 22:17:56
<CONNECT>
*WARNING:still in connecting to <db_serv-1:1901>[127.0.0.1:10070]:2019-03-26 22:17:55
<BRIDGE>
*updated on:2019-03-26 22:17:55
       size       head       tail       opted      opting     max_size   min_size   ave_size   dropped    latest_drop          reseted    latest_reset         

>>SEND 5121050    0          0          0          0          0          0          0          0          -                    11         2019-03-26 22:17:55 
>>RECV 5121050    0          0          0          0          0          0          0          0          -                    1          2019-03-26 22:17:59

```
这里详细介绍一下STAT的各个监控内容:
1) \<FLAG\>:表明节点是否有效节点。一般是valid.在重载配置时，如果节点不在新的配置当中，则节点如果删除失败，则会标记为失效
2) \<UPDATE\>:节点上次上报的状态时间。因为节点是定期大概为10秒上报一次状态，所以这里是最近一次的上报时间
3) \<PROC\>: 该节点的proc_name和proc_id
4) \<ADDR\>: 该节点运行的地址 ip和port
5) \<MY-CONNECT\>: 该manager到节点的链接状态.[connected]或者[connecting]
6) \<RUN\>: 记录节点的运行信息。包括节点拉起的时间、最近一次重载配置的时间和结果、关停时间(如果被停掉)。同时可以监控upper业务进程是否运行，如果业务进程执行，则同时会给出错误提示  
7) \<CONNECT\>: 记录节点的链接信息。如果节点有链接问题则会上报最近一次尝试链接的节点状况，否则显示connect all
8) \<BRIDGE\>:显示该节点与上层业务进程的缓冲区信息及与其他节点的通信整体数据。  
    SEND代表与业务进程相关的发送缓冲区及发送到其他节点的通道；  
    RECV代表与业务进程相关的接收缓冲区及接收其他节点的通道  
    * size: 业务进程缓冲区长度
    * head: 业务进程缓冲区队头
    * tail: 业务进程缓冲区队尾
    * opted: 处理过的业务包数
    * opting: 正在缓冲区里处理的包数
    * max_size: 处理过的最长包长
    * min_size: 处理过的最短包长
    * ave_size: 处理过的平均包长
    * drop: 丢包数
    * latest_drop: 最近一次丢包的时间
    * reseted: 重置与其他节点的链接数
    * latest_reset: 最近一次重置链接的时间  
* **【PROB-CONN】<proc_name>[\*]**  
该命令用来检视节点<proc_name>[\*]的网络连接状况。它会筛选出有网络连接错误的节点，同时返回该节点信息。这里的<proc_name>允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。如果使用PROB-CONN *则检视所有节点的网络信息
```
【PROB-CONN db_serv*】
==========================
----------[1]----------
<FLAG>               valid
<UPDATE>             2019-03-26 22:17:56
<PROC>               db_serv-1:1901
<ADDR>               127.0.0.1:10070
<MY-CONNECT>         [connecting]
<RUN>
*shut down:2019-03-26 22:14:58
*ERROR:upper process may not run:2019-03-26 22:17:58
<CONNECT>
<BRIDGE>

该命令探查所有db_serv节点的网络问题，返回发现db_serv-1节点出现了网络故障

【PROB-CONN conn_serv*】
==========================
No Result Found!  Please check!
该命令探查所有conn_serv节点的网络问题，未发现此类节点有网络故障

``` 
* **【PROB-SYS】<proc_name>[\*]** 
该命令用来检视节点<proc_name>[\*]的运行状况。它会筛选出可能有运行问题的节点，同时返回该节点信息。这里的<proc_name>允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。如果使用PROB-CONN *则检视所有节点的运行信息
```
PROB-SYS db_serv*
==========================
【PROB-SYS db_serv*】
==========================
----------[1]----------
<FLAG>               valid
<UPDATE>             2019-03-26 22:17:56
<PROC>               db_serv-2:1902
<ADDR>               127.0.0.1:10072
<MY-CONNECT>         connected
<RUN>
*started:2019-03-26 20:53:39
*ERROR:upper process may not run:2019-03-26 22:17:58
<CONNECT>
*connect all:2019-03-26 22:18:01
<BRIDGE>
       size       head       tail       opted      opting     max_size   min_size   ave_size   dropped    latest_drop          reseted    latest_reset         

>>SEND 5121050    0          0          0          0          0          0          0          0          -                    0          -                   
>>RECV 5121050    0          0          0          0          0          0          0          0          -                    0  
----------[2]----------
<FLAG>               valid
<UPDATE>             2019-03-26 22:17:59
<PROC>               db_serv-1:1901
<ADDR>               127.0.0.1:10070
<MY-CONNECT>         [connecting]
<RUN>
*shut down:2019-03-26 22:14:58
*ERROR:upper process may not run:2019-03-26 22:17:58
<CONNECT>
<BRIDGE>

这里探查db_serv*所有节点的运行状况，返回了两个节点。db_serv-2显示了其业务进程可能未启动；db_serv-1显示了已经关停
```
* **【PROB-ANY】<proc_name>[\*]** 
该命令用来检视节点<proc_name>[\*]的任意错误包括网络和运行问题。它会筛选出可能有问题的节点，同时返回该节点信息。这里的<proc_name>允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。如果使用PROB-CONN *则检视所有节点的错误信息

* **【ROUTE】 <src_proc_name>[\*] <dst_proc_name>[\*]**  
该命令用来查询源节点到目标节点的通道信息。其中节点名允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。* 代表所有的节点
```
ROUTE conn_serv-1 logic_serv-1
【ROUTE conn_serv-1 logic_serv-1】
==========================
                                 opted      opting     max_size   min_size   ave_size   dropped    latest_drop          reseted    latest_reset         delay      buff       buffing    max-buffed

-----------------------------------------------------
>>logic_serv-1                     0          0          0          0          0          0          -                    0          -                    0          204842     0          0         

<<logic_serv-1                     0          0          0          0          0          0          -                    4294967295 -                    0          0          0          0


```
其中>>代表发射通道(如果存在)； <<代表接收通道(如果存在)  
_这里都只统计业务包数，系统内部包不纳入统计_
1. opted: 处理过的包数
2. opting: 正在处理的包数
3. max_size: 处理过的最大包长
4. min_size: 处理过的最小包长
5. ave_size: 处理过的平均包长
6. dropped: 丢包数
7. latest_drop: 最近一次丢包时间
8. reset: 重置通道(链接)数
9. latest_rest: 最近一次重置的时间
8. delay:延迟时间(ms)。在发射通道中，该时间代表数据留存于发送缓冲区里的平均时间；在接收通道中，该时间代表包从发送到收包的平均时间
9. buff:通道缓冲区长度。发射通道和接收通道均有暂存的动态缓冲区，用来存储暂时无法发送或者接收到但业务缓冲区满暂时无法向上投递的接收包。发射通道的缓冲区上限为10M，接收缓冲区上限为1M
10. buffing: 当前缓冲区内缓存的字节
11. max-buffed: 缓冲区曾到过的最高水位

我们在conn_serv-3和logic_serv-1之间分别拉起两个业务进程收发包，具体请参考demo/echo
```
>./tester -i 1601 -N cfg_template -s &
[1] 74419
act as a server...

>./tester -i 1893 -t 1601 -N cfg_template -c
act as a client...
tt gg
[server]: tt gg

detfsfst
[server]: detfsfst

show me the money
[server]: show me the money

cs is a dog
[server]: cs is a dog

再执行命令
ROUTE conn_serv-3 logic_serv-1
==========================
【ROUTE conn_serv-3 logic_serv-1】
==========================
                                 opted      opting     max_size   min_size   ave_size   dropped    latest_drop          reseted    latest_reset         delay      buff       buffing    max-buffed

-----------------------------------------------------
>>logic_serv-1                     4          0          17         5          9          0          -                    0          -                    0          204842     0          42        

<<logic_serv-1                     4          0          28         16         20         0          -                    4294967295 -                    49         0          0          0

注意接收链接重置不被纳入统计，所以使用默认值4294967295

作为对照，颠倒一下收发进程
ROUTE logic_serv-1 conn_serv-3
==========================
【ROUTE logic_serv-1 conn_serv-3】
==========================
                                 opted      opting     max_size   min_size   ave_size   dropped    latest_drop          reseted    latest_reset         delay      buff       buffing    max-buffed

-----------------------------------------------------
>>conn_serv-3                      4          0          28         16         20         0          -                    1          2019-04-18 20:53:31  0          204842     0          53        

<<conn_serv-3                      4          0          17         5          9          0          -                    4294967295 -                    46         0          0          0 
```  
* **【LOG-DEGREE】 <proc_name>[\*]** 
该命令用来动态调整节点<proc_name>[\*]的日志粒度，以监控一些性能问题。这里的<proc_name>允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。如果使用LOG-DEGREE *则调整所有节点的日志粒度  
    * 0: 按秒打印(默认粒度)
    * 1: 按毫秒打印
    * 2: 按微秒打印
    * 3: 按纳秒打印
```
LOG-DEGREE logic_serv-1 2
==========================
【LOG-DEGREE logic_serv-1 2】
==========================
OK

按照微秒打印日志，查看如下：
[2019-04-19 16:54:12 debug] read_client_socket recv an pack! value:7429 pack_len:7435 pos:7435 tail:7435. src:1 dest:1601 pkg_type:2
[2019-04-19 16:54:12  info] <recv_inner_proto> proto:7 src:1 ts:1555664052936
[2019-04-19 16:54:12  info] <recv_inner_proto_req> proto:7 src:1 ts:1555664052936
[2019-04-19 16:54:12 debug] <proc_id2_target> fetch hash success! proc_id:1
* [2019-04-19 16:54:12  info] <recv_inner_proto_req> chg-log-degree from [__carrier_manager__-0:1] , new-degree:2 *
[2019-04-19 16:54:12:936846 debug] <send_inner_proto> success! proto:8 ret:0
[2019-04-19 16:54:13:839231  info] <connect_to_remote> connect to proc:1901,16[127.0.0.1:10070] in progress
[2019-04-19 16:54:13:839268  info] <insert_hash_map> [target] success! type:1 value:16 refer:0xEFE4B0
[2019-04-19 16:54:13:839285  info] handle_connecting_fd. connecting fd:16 readable and writable.[127.0.0.1:10070].
[2019-04-19 16:54:13:839299 error] err:Connection refused
[2019-04-19 16:54:13:839309 error] handle_connecting_fd.connecting fd:16 readable and writable. re-connect to [127.0.0.1:10070] wrong.
[2019-04-19 16:54:13:839321  info] <del_from_hash_map> [target] success! type:1 value:16 rest_count:13
[2019-04-19 16:54:13:839340  info] <close_target_fd> close target success! fd:16 proc[db_serv-1:1901] addr:<127.0.0.1:10070>
```
* **【LOG-LEVEL】 <proc_name>[\*]** 
该命令用来动态调整节点<proc_name>[\*]的日志等级，以打印不同级别的日志。这里的<proc_name>允许使用简单的后缀通配符，比如db_serv\*代表所有db_serv起始的节点。如果使用LOG-LEVEL *则调整所有节点的日志级别。_日志级别verbose<debug<info<err<fatal_  
    * 0: 打印info等级日志(默认等级)
    * 1: 打印verbose等级日志
    * 2: 打印debug等级日志
    * 3: 打印err等级日志
```
LOG-LEVEL logic_serv-1 3
==========================
【LOG-LEVEL logic_serv-1 3】
==========================
OK
调节日志级别到err级

效果如下：
[2019-04-19 17:01:10  info] <del_from_hash_map> [target] success! type:1 value:16 rest_count:13
[2019-04-19 17:01:10  info] <close_target_fd> close target success! fd:16 proc[db_serv-1:1901] addr:<127.0.0.1:10070>
[2019-04-19 17:01:10  info] <fd_2_client> fetch hash not valid try to search in-line! fd:16
[2019-04-19 17:01:10 error] read_client_socket can not find fd:16
[2019-04-19 17:01:13  info] <fd_2_target> fetch hash not valid try to search in-line! fd:2
[2019-04-19 17:01:13 debug] read_client_socket recv an pack! value:7429 pack_len:7435 pos:7435 tail:7435. src:1 dest:1601 pkg_type:2
[2019-04-19 17:01:13  info] <recv_inner_proto> proto:9 src:1 ts:1555664473212
[2019-04-19 17:01:13  info] <recv_inner_proto_req> proto:9 src:1 ts:1555664473212
[2019-04-19 17:01:13 debug] <proc_id2_target> fetch hash success! proc_id:1
*[2019-04-19 17:01:13  info] <recv_inner_proto_req> chg-log-level from [__carrier_manager__-0:1] , new-level:3*
[2019-04-19 17:01:14 error] err:Connection refused
[2019-04-19 17:01:14 error] handle_connecting_fd.connecting fd:16 readable and writable. re-connect to [127.0.0.1:10070] wrong.
[2019-04-19 17:01:14 error] read_client_socket can not find fd:16
[2019-04-19 17:01:17 error] err:Connection refused
[2019-04-19 17:01:17 error] handle_connecting_fd.connecting fd:16 readable and writable. re-connect to [127.0.0.1:10070] wrong.
[2019-04-19 17:01:17 error] read_client_socket can not find fd:16
[2019-04-19 17:01:21 error] err:Connection refused
[2019-04-19 17:01:21 error] handle_connecting_fd.connecting fd:16 readable and writable. re-connect to [127.0.0.1:10070] wrong.
[2019-04-19 17:01:21 error] read_client_socket can not find fd:16
[2019-04-19 17:01:24 error] err:Connection refused
[2019-04-19 17:01:24 error] handle_connecting_fd.connecting fd:16 readable and writable. re-connect to [127.0.0.1:10070] wrong.
[2019-04-19 17:01:24 error] read_client_socket can not find fd:16
```
