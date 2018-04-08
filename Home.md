os.setsid:将当前进程设置为会话的领导者，然后将该进程设置为新的进程组的领导者。
所以当当前进程已经为会话领导者或者进程组领导者，使用该方法回报错？--not permmited
一个会话可以认为即一个终端，一个会话包含一个前台进程组负责io以及设备输入输出，以及多个后台进程组，一个进程组包含多个进程。
可以使用如下名称查看进程的进程组领导者以及会话的领导者：
ps -o pid pgid ppid comm

关于 sigterm以及sigkill：
[sigterm vs sigkill](https://major.io/2010/03/18/sigterm-vs-sigkill/)
大体意思就是：sigterm告诉进程要终止，但进程可以不做响应。 而sigkill是绕过原进程告诉init进程去kill原进程，除了僵尸进程以及不可被中断的进程都可以被kill掉。