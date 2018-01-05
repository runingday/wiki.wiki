# sed零宽断言

<pre>
[sa_cluster@data01 ~]$ lsblk -f
NAME    FSTYPE LABEL UUID MOUNTPOINT
xvda
└─xvda1                   /
xvdc
├─xvdc1                   /data1
└─xvdc2                   /data2
xvdb
└─xvdb1                   /data

[sa_cluster@data01 ~]$ lsblk -f | sed -n '/\//p' | grep -oP '(?=x).*'
xvda1                   /
xvdc1                   /data1
xvdc2                   /data2
xvdb1                   /data
[sa_cluster@data01 ~]$ lsblk -f | sed -n '/\//p' | grep -oP '(?<=x).*'
vda1                   /
vdc1                   /data1
vdc2                   /data2
vdb1                   /data
</pre>