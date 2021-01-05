#生命周期介绍
1. 创建AService
(1) 启动AService；
***

(2) 依次打印：onCreate->onStartCommand。
(3) 退出页面Activity，依次打印：onTrimMemory。这个时候虽然应用页面退出了，service依旧在运行，除非主动退出service或者结束进程。
