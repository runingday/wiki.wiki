# 总结
$* $@ 在没有双引号引用的情况下，情况是相似的。 
"$*" "$@" 在有双引号引用的情况下:
1. "$*"会把程序后面所接的所有参数作为一个参数
2. "$@"会把程序后面所接的所有参数识别成多个参数，在这里如果所接参数有""引用的字符串，不管中间是否有空格，都会将其识别为单个参数。 

<pre>
#!/bin/bash
echo Dollar Star is $*
echo "Dollar Star in double quotes is $*"
echo Dollar At is $@
echo "Dollar At in double quotes is $@"
echo
echo "Looping through Dollar Star"

#with $* and no quotes, each word is treated as a separate word
for i in $*
do
	echo "Parameter is $i"
done

echo
echo "looping through Dollar Star with double quotes"

#with "$*" the whole list is treated as a single parameter
for i in "$*"
do
	echo "parameter is $i"
done
echo
echo "Looping through Dollar At"

#$@ with no quotes acts the same as $*
for i in $@
do
echo "Parameter is $i"
done
echo
echo "Looping through Dollar At with double quotes"
#"$@" perserves what the caller presumably intended; "Two  THREE" is a single argument, with the spaces between those words preserved
for i in "$@"
do
echo "Parameter is $i"
done
</pre>

## 执行脚本 
`bash star.sh one "two   three" four         five`

