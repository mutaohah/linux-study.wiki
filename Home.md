os.setsid:将当前进程设置为会话的领导者，然后将该进程设置为新的进程组的领导者。
所以当当前进程已经为会话领导者或者进程组领导者，使用该方法回报错？--not permmited
一个会话可以认为即一个终端，一个会话包含一个前台进程组负责io以及设备输入输出，以及多个后台进程组，一个进程组包含多个进程。
可以使用如下名称查看进程的进程组领导者以及会话的领导者：
ps -o pid pgid ppid comm

关于 sigterm以及sigkill：
SIGTERM vs. SIGKILL
March 18, 2010 By Major Hayden 42 Comments

Sending signals to processes using kill on a Unix system is not a new topic for most systems administrators, but I’ve been asked many times about the difference between kill and kill -9.

Anytime you use kill on a process, you’re actually sending the process a signal (in almost all situations – I’ll get into that soon). Standard C applications have a header file that contains the steps that the process should follow if it receives a particular signal. You can get an entire list of the available signals on your system by checking the man page for kill.

Consider a command like this:


kill 2563
1
kill 2563
This would send a signal called SIGTERM to the process. Once the process receives the notice, a few different things can happen:

the process may stop immediately
the process may stop after a short delay after cleaning up resources
the process may keep running indefinitely
The application can determine what it wants to do once a SIGTERM is received. While most applications will clean up their resources and stop, some may not. An application may be configured to do something completely different when a SIGTERM is received. Also, if the application is in a bad state, such as waiting for disk I/O, it may not be able to act on the signal that was sent.

Most system administrators will usually resort to the more abrupt signal when an application doesn’t respond to a SIGTERM:


kill -9 2563
1
kill -9 2563
The -9 tells the kill command that you want to send signal #9, which is called SIGKILL. With a name like that, it’s obvious that this signal carries a little more weight.

Although SIGKILL is defined in the same signal header file as SIGTERM, it cannot be ignored by the process. In fact, the process isn’t even made aware of the SIGKILL signal since the signal goes straight to the kernel init. At that point, init will stop the process. The process never gets the opportunity to catch the signal and act on it.

However, the kernel may not be able to successfully kill the process in some situations. If the process is waiting for network or disk I/O, the kernel won’t be able to stop it. Zombie processes and processes caught in an uninterruptible sleep cannot be stopped by the kernel, either. A reboot is required to clear those processes from the system.

