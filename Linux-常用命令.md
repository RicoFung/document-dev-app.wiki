```
1. export env_var=value #修改环境变量

2. env #查看环境变量值

3. hostname #显示主机名

4. readlink -f filename #文件的完整路径

5. tar xzf filename.tar.gz; #解压, 后面加上 -C dirname,表示解压到某个目录.

6. tar czf filename.tar.gz dirname #压缩

7. ctr+R用关键字搜索我们使用过的命令。

8. history #查看历史命令

9. kill -9 PID #kill掉某个进程

10. kill %<jobid> #kill jobid对应的进程

11. ll -rt #列出所有文件，并安修改时间反向排序,-r表示反向，-t表示按时间排序。

　　ll等价于ls -l,它以日志列表的格式显示文件信息。每项包含9个字段。

12. ps #列出所有活动进程,常用的有ps -ef 和ps aux，-e表示所有程序，e表示列出程序所使用的环境变量，f表示显示树状结构，表示

　　　　程序的相互关系。a表示所有程序(except session leaders),u表示user-oriented format,x 显示无控制终端的进程。

　　　　ps aux显示结果中第一项表示进程拥有者或拥有者ID，第二项表示PID

14. grep xx ./ -rn #在当前目录下递归查找关键词xx，打出行号。

15. ps aux | grep abc #含有abc的活动进程， grep -v abc不含abc的活动进程。进程状态有如下几种：

　　D 不可中断 Uninterruptible（usually IO）
　　R 正在运行，或在队列中的进程
   　S 处于休眠状态
　　T 停止或被追踪
　　Z 僵尸进程

16. netstat #显示网络相关信息，常用netstat -nalp。a:显示所有选项，n：拒绝显示别名，能显示数字的全部转化成数字

　　　　　　l: 仅列出有在 Listen (监听) 的服務状态; p:显示建立相关链接的程序名. 

17. dirname xx #输出一个路径的除文件名之外的其余部分,./xx.txt，输出为.

18. nc #想要连接到某处: nc [-options] hostname port[s] [ports] …

　　　　绑定端口等待连接: nc -l -p port [-options] [hostname] [port]

　　　　聊天：host1: nc -lp port;  host2: nc hostname port 这样就可以相互发信息了。

　　　　文件传输：host1: nc -lp port > log.txt;    host2: nc hostname port  < log.txt

　　　　端口扫描：nc -v -z -w2 192.168.0.80 1-140 # -v：详细输出；-z：关掉输入输出；-w：secs timeout.

19. telnet #Internet远程登陆服务的标准协议和主要方式，使用telnet hostname port.

19. screen # screen -S xx:建立一个session；C-a d离开这个session；screen -ls :列出screen session； screen -r xx: 恢复session。

20. nohup #nohup 命令运行由 Command 参数和任何相关的 Arg 参数指定的命令，忽略所有挂断（SIGHUP）信号。

　　　　　　如果不将 nohup 命令的输出重定向，输出将附加到当前目录的 nohup.out 文件中。

21. 重定向 #1:标准输出；2：错误输出；如 sh test.sh > res.out 2>&1 ，将标准错误输出重定向到标准输出，标准输出又重定向到res.out. 1>&-关闭标准输出。

22. chown [user] -R /data/app/prod/[directory]，授予用户[user]目录[directory]权限
```

```
Ctrl+a跳到本行的行首，
Ctrl+e则跳到页尾。
Ctrl+u删除当前光标前面的文字
ctrl+k-删除当前光标后面的文字
Ctrl+w和Alt+d-对于当前的单词进行删除操作，w删除光标前面的单词的字符，d则删除后面的字符
Alt+Backsapce-删除当前光标后面的单词，
如果删除错误，使用Ctrl+y进行恢复Ctrl+L进行清屏操作

ctrl+a:光标移到行首。
ctrl+b:光标左移一个字母
ctrl+c:杀死当前进程。
ctrl+d:退出当前 Shell。
ctrl+e:光标移到行尾。
ctrl+h:删除光标前一个字符，同 backspace 键相同。
ctrl+k:清除光标后至行尾的内容。
ctrl+l:清屏，相当于clear。
ctrl+r:搜索之前打过的命令。会有一个提示，根据你输入的关键字进行搜索bash的history
ctrl+u: 清除光标前至行首间的所有内容。
ctrl+w: 移除光标前的一个单词
ctrl+t: 交换光标位置前的两个字符
ctrl+y: 粘贴或者恢复上次的删除
ctrl+d: 删除光标所在字母;注意和backspace以及ctrl+h的区别，这2个是删除光标前的字符
ctrl+f: 光标右移
ctrl+z : 把当前进程转到后台运行，使用’ fg ‘命令恢复。比如top -d1 然后ctrl+z ，到后台，然后fg,重新恢复
esc组合
esc+d: 删除光标后的一个词
esc+f: 往右跳一个词
esc+b: 往左跳一个词
esc+t: 交换光标位置前的两个单词。
```