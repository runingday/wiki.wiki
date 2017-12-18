# 查看日志 

***
 
Exiting because log truncation is not allowed for partition event_topic-2, Current leader 89's latest offset 21003497 is less than replica 90's latest offset 21003515 

***
遇到上面的报错，首先可以判断是89出了问题，先关闭kafka，然后把以89为leader的partition修改成-1，让kafka自己去选举

<pre>
[zk: localhost:2181(CONNECTED) 60] get /brokers/topics/event_topic/partitions/1/state
{"controller_epoch":21,"leader":-1,"version":1,"leader_epoch":21,"isr":88]}
cZxid = 0x2000002bf
ctime = Fri Oct 27 16:38:03 CST 2017
mZxid = 0x3000889cd
mtime = Mon Dec 18 13:58:35 CST 2017
pZxid = 0x2000002bf
cversion = 0
dataVersion = 32
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 75
numChildren = 0
[zk: localhost:2181(CONNECTED) 61] set /brokers/topics/event_topic/partitions/1/state {"controller_epoch":21,"leader":-1,"version":1,"leader_epoch":20,"isr":[88]}  //isr 要设置成Replicas包含的. 
cZxid = 0x2000002bf
ctime = Fri Oct 27 16:38:03 CST 2017
mZxid = 0x300088a8a
mtime = Mon Dec 18 14:03:23 CST 2017
pZxid = 0x2000002bf
cversion = 0
dataVersion = 33
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 76
numChildren = 0
</pre>