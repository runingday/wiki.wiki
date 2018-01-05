
## 1. 查看/etc/hosts文件 cat /etc/hosts
<pre>
# next line is commented by sensors analytics installer at 2016-07-07 15:38:04.850047
# 127.0.0.1 cloud.sa cloud
# next line is commented by sensors analytics installer at 2016-07-07 15:38:04.850238
# 127.0.0.1   localhost localhost.localdomain
# next line is commented by sensors analytics installer at 2016-10-25 16:10:21.961736
# 127.0.0.1 cloud.sa cloud
# next line is commented by sensors analytics installer at 2016-10-25 16:10:21.961997
# 127.0.0.1   localhost localhost.localdomain
127.0.0.1 cloud.sa cloud
127.0.0.1   localhost localhost.localdomain
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
10.10.82.222 update.sensorsdata.cn update
10.10.82.222 download.sensorsdata.cn download
# end

127.0.0.1 10-10-29-37
10.10.29.37 10-10-29-37
</pre>

## 2. 处理/etc/hosts文件
<pre>
grep -v "^#" /etc/hosts | while read ip name alias
do
if [ ! -z "$name" ];then
	if [ $ip  != "127.0.0.1" ] && [ $ip != "::1" ]; then
		echo -en "IP is $ip - its name is $name"
		if [ ! -z "$alias" ];then
			echo "	Aliases: $alias"
		else
			echo
		fi
	fi
fi
done
</pre>