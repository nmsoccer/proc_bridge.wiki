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
该命令用来检查某个进程的运行状况是否正常，同时也可以反映通道是否通畅
```
PING db_serv-1
==========================
【PING db_serv-1】
==========================
PONG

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
*updated on:2019-03-26 22:17:52
       size       head       tail       opted      opting     max_size   min_size   ave_size   dropped    latest_drop          reseted    latest_reset         

>>SEND 5121050    0          0          0          0          0          0          0          0          -                    47         2019-03-26 22:17:51 
>>RECV 5121050    0          0          0          0          0          0          0          0          -                    1          2019-03-26 22:15:48

```
这里详细介绍一下STAT的各个监控内容:
1) <FLAG>:表明节点是否有效节点。一般是valid.在重载配置时，如果节点不在新的配置当中，则节点如果删除失败，则会标记为失效
2) <UPDATE>:节点上次上报的状态时间。因为节点是定期大概为10秒上报一次状态，所以这里是最近一次的上报时间
3) <PROC>: 该节点的proc_name和proc_id
4) <ADDR>: 该节点运行的地址 ip和port
5) <MY-CONNECT>: 该manager到节点的链接状态.[connected]或者[connecting]
6) <RUN>: 记录节点的运行信息。包括节点拉起的时间、最近一次重载配置的时间和结果、关停时间(如果被停掉)。同时可以监控upper业务进程是否运行，如果业务进程执行，则同时会给出错误提示  
7) <CONNECT>: 记录节点的链接信息。如果节点有链接问题则会上报最近一次尝试链接的节点状况，否则显示connect all
8) <BRIDGE>:显示该节点的
