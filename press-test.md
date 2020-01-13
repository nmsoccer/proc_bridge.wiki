# 性能测试  
### 说明 
* **概述**   
测试使用两个业务进程，一个负责收包recver，一个负责发包sender。 由于单向收发包很容易造成缓冲区填满，所以采用双向收发包，即recver在收到来自sender的第一个包之后反向发包，同时sender负责接收来自recver的反向包。
* **机制** 
1) sender按照参数读取文件，并将其全部读入内存，然后按照固定包长发包;recver按照参数指定的包长(和sender发包长度一致)进行收包，收包结束后写入文件，然后对比收发包文件的md5，进行校验
2) recver收到来自sender的第一个包之后，立即将已分配的随机化内存数据(与sender发送文件大小相同)反向发包给sender，包长与上保持一致，在收发完毕之后两者均将内存数据写入临时文件，进行数据校验
* **场景**   
同机部署测试；异机部署测试 
* **机器**    
Intel(R) Xeon(R) CPU E5-2620 v3 @ 2.40GHz 4核 15G 千兆网卡 

### 同机测试
* 安装  
1）参见https://github.com/nmsoccer/proc_bridge 安装必要的运行库  
2）进入demo/press/目录  
3）./build install 拉起carrier进程    
4）./make_press.sh 生成recver,sender测试进程  
5）./manager -i 1 -N press 拉起控制端，然后执行命令`LOG-LEVEL sender 3` 和 `LOG-LEVEL recver 3` 将执行进程日志调至err级别,具体请参考https://github.com/nmsoccer/proc_bridge/wiki/manager  

   
* 运行
   
  * 拉起recver进程: `./recver -f ./data.recv -P 2048 -S 1012830316`
    * -f:指定接收数据所保存的文件，用于数据校验
    * -P:指定包长，需要和sender的参数一致
    * -S:发送的文件大小用于预分配缓冲区，需要和sender发送的文件-f 指定的参数大小一致  

  * 拉起recver进程: `./sender -P 2048 -f ./data.send`
    * -f:指定数据所发送的文件，需要自己上传，大小等于recver的-S参数
    * -P:指定包长，需要和recver的-P参数一致

* 结果
  * 保持文件大小不变，我们通过-P参数设置不同的包长，用于测试