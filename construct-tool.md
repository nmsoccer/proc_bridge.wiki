# 构建工具
构建工具位于carrier/tools/bridge_build.py  

### 环境依赖
构建脚本依赖于python.支持python2.x或python3.x  

### 功能列表
下面截取的菜单列表列举了工具主要功能  
```
usage:./bridge_build.py <OPTION> or python ./bridge_build.py <OPTION>
OPTION:
-h: show help
-a: deploy and build all proc bridges
-A <proc_name>: deploy and build a bridge of <proc_name>
-c: create all proc-bridge cfg files
-C <proc_name>: create proc-bridge cfg file of <proc_name>
-I: print cfg parsing info
-p: push all proc-bridge cfg file
-P <proc_name>: push proc-bridge cfg file of <proc_name>
-r: reload cfg file by all proc-bridge
-R <proc_name>: reload cfg file by proc-bridge of <proc_name>
-s: shut down all proc bridges
-S <proc_name>:shut down proc-bridge of <proc_name>
```  
### 各项说明  
这里说的节点进程均指proc_bridge系统中节点的lower层进程即carrier进程，与上层业务进程无关。业务进程的启停部署等需要业务层开发者自己处理。
* -h:  
打印帮助  
* **-a:  
打包并部署所有的节点二进制文件和配置文件到相应服务器目录，并拉起所有节点进程.适用于比如停机发布等需要系统整体更新的场合**  
* **-A <proc_name>:  
打包并部署某个节点之二进制文件和配置文件到相应服务器目录，并拉起该节点进程。需指定节点名<proc_name>**      
* **-c:  
生成系统所有节点的配置文件.执行该选项之后会在当前目录下生成cfg/配置目录。**  
* -C <proc_name>:  
为某个节点生成配置文件，需要指定节点名<proc_name>
* -I:
打印解析bridge.cfg配置文件之后的debug数据  
* **-p :  
推送所有的节点配置文件到对应服务器目录。适用于修改配置文件之后动态修改场合**  
* -P <proc_name>:  
推送某个节点的配置文件到对应服务器目录，需指定节点名<proc_name>  
* **-r:  
让所有节点进程重新加载配置**    
* -R <proc_name>:  
让某个节点进程重新加载配置，需指定节点名<proc_name>
* **-s:  
停止所有节点进程**  
* -S <proc_name>:  
停止某个节点进程，需指定节点名<proc_name>  

### 应用场景
* 以template为例，生成bridge.cfg的所有节点配置。执行如下: 
```
[nmsoccer@xx cfg_template]$python ./bridge_build.py -c
version:2
---------[Parse Config file]------------
---------[Create Cfg]------------
create_cfg success!

[nmsoccer@xx cfg_template]$tree cfg/
cfg/
|-- __carrier_manager__-0
|   `-- carrier.cfg
|-- __carrier_manager__-1
|   `-- carrier.cfg
|-- conn_serv-1
|   `-- carrier.cfg
|-- conn_serv-2
|   `-- carrier.cfg
|-- conn_serv-3
|   `-- carrier.cfg
|-- db_serv-1
|   `-- carrier.cfg
|-- db_serv-2
|   `-- carrier.cfg
|-- logic_serv-1
|   `-- carrier.cfg
|-- logic_serv-2
|   `-- carrier.cfg
`-- logic_serv-3
    `-- carrier.cfg
```
_这里生成的carrier.cfg由脚本自动生成，无需手动编辑和修改_  
* 拉起bridge.cfg里定义的所有节点:
```
[nmsoccer@xx cfg_template]$python ./bridge_build.py -a
version:2
---------[Build Bridge]------------
...
<<proc_name: db_serv-2>>
./deploy_proc.sh db_serv-2 1902 127.0.0.1 10072 nmsoccer /home/nmsoccer/proc_bridge/cfg_template 0 50 50 cfg_template
try to deploy db_serv-2 to nmsoccer@127.0.0.1[10072]:/home/nmsoccer/proc_bridge/cfg_template
copy carrier.1902.tar.gz and carrier.1902.md5 to /home/nmsoccer/proc_bridge/cfg_template/db_serv-2 success!
unzip carrier.1902.tar.gz success~
try to delete shm...
try to create shm...
try to start carrier...
name_space:cfg_template
deploy finish
<<proc_name: db_serv-1>>
./deploy_proc.sh db_serv-1 1901 127.0.0.1 10070 nmsoccer/home/nmsoccer/proc_bridge/cfg_template 0 50 50 cfg_template
try to deploy db_serv-1 to nmsoccer@127.0.0.1[10070]:/home/nmsoccer/proc_bridge/cfg_template
copy carrier.1901.tar.gz and carrier.1901.md5 to /home/nmsoccer/proc_bridge/cfg_template/db_serv-1 success!
unzip carrier.1901.tar.gz success~
try to delete shm...
try to create shm...
try to start carrier...
name_space:cfg_template
deploy finish
---------[Complete]------------
```  
* 停止bridge.cfg里配置的所有节点:
```  
[nmsoccer@xx cfg_template]$python ./bridge_build.py -s
version:2
---------[Shutdown Bridge]------------
SHUTING <<logic_serv-2[cfg_template:1602] <127.0.0.1:10086>>...
./deploy_proc.sh logic_serv-2 1602 127.0.0.1 10086 nmsoccer /home/nmsoccer/proc_bridge/cfg_template 1 0 0 cfg_template
try to shutdown carrier logic_serv-2[cfg_template:1602]<127.0.0.1:10086>
shut logic_serv-2 success!
 
 
SHUTING <<logic_serv-3[cfg_template:1603] <127.0.0.1:10087>>...
./deploy_proc.sh logic_serv-3 1603 127.0.0.1 10087 nmsoccer /home/nmsoccer/proc_bridge/cfg_template 1 0 0 cfg_template
try to shutdown carrier logic_serv-3[cfg_template:1603]<127.0.0.1:10087>
shut logic_serv-3 success!
 
 
SHUTING <<logic_serv-1[cfg_template:1601] <127.0.0.1:10083>>...
./deploy_proc.sh logic_serv-1 1601 127.0.0.1 10083 nmsoccer /home/soullei/proc_bridge/cfg_template 1 0 0 cfg_template
try to shutdown carrier logic_serv-1[cfg_template:1601]<127.0.0.1:10083>
shut logic_serv-1 success!
...
```
* 生成配置，并将生成的配置推送到节点db_serv-1同时让其加载配置:  
```
[nmsoccer@xx cfg_template]$ python ./bridge_build.py -c
version:2
---------[Parse Config file]------------
---------[Create Cfg]------------
create_cfg success!

[nmsoccer@xx cfg_template]$ python ./bridge_build.py -P db_serv-1
version:2
---------[Pushing Cfg <db_serv-1>]------------
PUSHING <<db_serv-1[cfg_template:1901] <127.0.0.1:10070>>...
./deploy_proc.sh db_serv-1 1901 127.0.0.1 10070 nmsoccer/home/nmsoccer/proc_bridge/cfg_template 2 0 0 cfg_template
try to update cfg_template:db_serv-1 carrier.cfg
copy ./cfg/db_serv-1/carrier.cfg to /home/nmsoccer/proc_bridge/cfg_template/db_serv-1 success!
 
[nmsoccer@xx cfg_template]$ python ./bridge_build.py -R db_serv-1
version:2
---------[Reload Cfg <db_serv-1>]------------
RELOAD CFG <<db_serv-1[cfg_template:1901] <127.0.0.1:10070>>...
./deploy_proc.sh db_serv-1 1901 127.0.0.1 10070 nmsoccer/home/nmsocer/proc_bridge/cfg_template 3 0 0 cfg_template
try to reload cfg of cfg_template:db_serv-1
reload to 144062
reload finish
```    