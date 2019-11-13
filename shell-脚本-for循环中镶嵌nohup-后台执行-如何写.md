参考此处：[https://blog.csdn.net/yijiaobani/article/details/94836269](https://blog.csdn.net/yijiaobani/article/details/94836269)

```
for i in  [0-9]*; #1
    do 
    cd $i; #2
    echo "nohup run.sh &" | bash; #2
    cd ../;
done
```