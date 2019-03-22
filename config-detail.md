# 配置文件

### 概要
proc_bridge系统使用bridge.cfg文件提供系统运行的各项信息配置。如果想部署多个不同的proc_bridge系统，应将不同的bridge.cfg文件放置于不同目录下分开管理  

### 模板
下面提供一个简单模板,该模板既体现了之前示意图上的三层架构，同时也作为后续其他页面的说明样例.  
_ps:为了便于部署，各进程的IP均填写本地地址以便演示_  

```
##########################CONGIGURE##################################
#BRIDGE_USER
#部署环境使用的用户名
[BRIDGE_USER]
nmsoccer
[/BRIDGE_USER]

#BRIDGE_DIR
#部署安装的目录(绝对路径)
[BRIDGE_DIR]
/home/nmsoccer/proc_bridge
[/BRIDGE_DIR]

#NAME_SPACE
#使用proc_bridge的系统所属名字空间。防止多个proc_bridge系统部署时可能产生的冲突
[NAME_SPACE]
cfg_template
[/NAME_SPACE]

#MANAGER_ADDR
#proc_bridge管理端所在的地址. 
#地址由IP:PORT构成.
#可以声明多个管理端地址(最多不超过1000个)，地址由;隔开
[MANAGER_ADDR]
#127.0.0.1:10000; 127.0.0.1:10001; 127.0.0.1:10002;
127.0.0.1:10000; 127.0.0.1:10001
[/MANAGER_ADDR]

#S/R CHANNEL SIZE
#默认的发送&接收缓冲区长度
[DEFAULT_SEND_SIZE]
50
[/DEFAULT_SEND_SIZE]

[DEFAULT_RECV_SIZE]
50
[/DEFAULT_RECV_SIZE]

#PROC
#每一行表示一个需要通信的进程
#格式：进程名 = 全局ID : IP : PORT : SEND_SIZE : RECV_SIZE
#进程名：业务进程名.
#全局ID：业务进程在具体业务系统中的唯一ID. id属于[1,1000]为保留id,请勿使用
#IP:	 业务进程部署的IP
#PORT:	 业务进程在proc_bridge系统中的通信端口
#SEND_SIZE: 业务进程<-->委托carrier进程的发送缓冲区长度(最大包数目). null or <=0 则使用[DEFAULT_SEND_SIZE]
#RECV_SIZE: 业务进程<-->委托carrier进程的接收缓冲区长度(最大包数目). null or <=0 则使用[DEFAULT_RECV_SIZE]
[PROC]
conn_serv-1 = 1891:127.0.0.1:10060
conn_serv-2 = 1892:127.0.0.1:10061
conn_serv-3 = 1893:127.0.0.1:10064

logic_serv-1 = 1601:127.0.0.1:10083
logic_serv-2 = 1602:127.0.0.1:10086
logic_serv-3 = 1603:127.0.0.1:10087

db_serv-1 = 1901:127.0.0.1:10070
db_serv-2 = 1902:127.0.0.1:10072
[/PROC]



#CHANNEL
#用于配制每个进程的发射通道。如果A需要与B互相通信，则A需要配置对B的发送通道；同时B配置对A的发送通道
#格式: proc_name:target_proc_name1,target_proc_name2,...
####通配符处理:在进程名合乎规范
#   proc_name='prefix+数字' 时，支持简单的通配处理: 
#   prefix[A]:prefixA
#   prefix[A-B]:prefixA 直到 prefixB (注意A<=B)
#   prefix[A;B]:prefixA 和 prefixB
#   prefix[A-B;C]:prefixA 直到 prefixB 和 prefixC
[CHANNEL]
conn_serv-[1-2;3]:logic_serv-[1;2;3]
logic_serv-[1-3]:conn_serv-[1-3],db_serv-[1;2]
db_serv-[1-2]:logic_serv-[1;2-3]
[/CHANNEL]
```
 
### 各项说明
* **注释**:  
以#起始行为注释行  
* **【BRIDGE_USER】**:   
部署proc_bridge系统所使用的用户  [必需]  
* **【BRIDGE_DIR】**:    
部署proc_bridge系统相关的进程及配置的安装目录，需要使用绝对路径 [必需]  
* **【NAME_SPACE】**:  
定义本proc_bridge系统的 **_名字空间_** ，由字符，下划线及数字构成,每个proc_bridge系统均唯一对应一个名字空间, 最长128字节。不同的系统之名字空间不能相同 [必需]  
* **【MANAGER_ADDR】**:
管理端地址。每个系统默认必须配置至少一个管理端地址。配置格式为IP:PORT[;IP:PORT]。如果有多个管理端地址，各地址之间用英文;分隔。[必需]  
* **【DEFAULT_SEND_SIZE】**:
默认的lower进程(carrier)与upper进程(业务进程)之间缓冲区的发送通道长度，该长度以最大包长的个数来定义。最大包长度见源文件proc_bridge_base.h:BRIDGE_PACKAGE_DATA_LEN,目前为100K。 [必需] 
* **【DEFAULT_RECV_SIZE】**:
默认的lower进程(carrier)与upper进程(业务进程)之间缓冲区的接收通道长度，该长度以最大包长的个数来定义。最大包长度见源文件proc_bridge_base.h:BRIDGE_PACKAGE_DATA_LEN,目前为100K。 [必需]  
* **【PROC】**:  
定义系统里参与通信的每一个 **_节点_**。 格式如下:  
进程名 = 全局ID : IP : PORT : SEND_SIZE : RECV_SIZE 
即：_<proc_name> = <proc_id>:<ip>:<port>:<send_size>:<recv_size>_  
  * _proc_name_: 解释如前所述，对upper业务进程的功能进行说明，配置文件内唯一，指代该通信节点名
  * _proc_id_: 全局唯一ID,指代该通信节点的全局id
  * _IP_: 该节点部署所在的机器IP
  * _PROT_: 该节点在部署机器上使用的端口号。(实际为lower进程使用，不为业务进程使用，且业务进程不应与其冲突)  
  * _SEND_SIZE_: 该节点中lower进程与upper进程之间缓冲区的发送通道长度，其单位与DEFAULT_SEND_SIE一样，代表最大包长的数目。如果不指定或<=0，使用DEFAULT_SEND_SIZE
  * _RECV_SIZE_: 该节点中lower进程与upper进程之间缓冲区的接收通道长度，其单位与DEFAULT_RECV_SIE一样，代表最大包长的数目。如果不指定或<=0，使用DEFAULT_RECV_SIZE

* **【CHANNEL】**:
定义每一个节点的发送目标。格式如下：
本节点:目标节点1,目标节点2,...  
即 _<my_proc_name>:<target_proc_name1>,<target_proc_name2>,..._ 出现的proc_name都必须在前面的【proc】配置项里定义。  
**为了配置方便，如果节点名由前缀+数字(prefix+number)构成，则可以使用以下规则**:
  * _prefix[A]_: 代表节点名prefixA  
  * _prefix[A-B]_: 代表节点prefixA直到节点prefixB 注意数字A应小于B  
  * _prefix[A;B]_: 代表节点prefixA和节点prefixB
  * _prefix[A-B;C]_: 代表节点prefixA直到prefixB和节点prefixC  
如配置所示:```logic_serv-[1-3]:conn_serv-[1-3],db_serv-[1;2]```    
表示logic_serv-1,logic_serv-2,logic_serv-3每个节点都配置发送通道到节点conn_serv-1,conn_serv-2,conn_serv-3和db_serv-1,db_serv-2


