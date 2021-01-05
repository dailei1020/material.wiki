#生命周期介绍
1. 创建AService
```class AService : Service() {
    private val tag = "dl"

    override fun onBind(intent: Intent): IBinder? {
        Log.d(tag,"AService onBind")
        return null
    }

    override fun onCreate() {
        Log.d(tag,"AService onCreate")
        Thread(Runnable {
            while (true) {
                Log.d(tag,"AService ...")
                Thread.sleep(1000)
            }
        }).start()
        super.onCreate()
    }

    override fun onDestroy() {
        Log.d(tag,"AService onDestroy")
        super.onDestroy()
    }

    override fun onLowMemory() {
        Log.d(tag,"AService onLowMemory")
        super.onLowMemory()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        Log.d(tag,"AService onStartCommand")
        return super.onStartCommand(intent, flags, startId)
    }

    override fun onTrimMemory(level: Int) {
        Log.d(tag,"AService onTrimMemory")
        super.onTrimMemory(level)
    }```