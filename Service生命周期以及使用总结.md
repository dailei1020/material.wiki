#生命周期介绍
1. 创建AService<br>
（1）启动AService；<br>
（2）依次打印：onCreate->onStartCommand。<br>
（3）退出页面Activity，依次打印：onTrimMemory。这个时候虽然应用页面退出了，service依旧在运行，除非主动退出service或者结束进程。<br>
2. 创建BService<br>
（1）启动BService<br>
（2）依次打印：onCreate->onStartCommand。如果这个时候A页面还在，A会打印onStartCommand。<br>
