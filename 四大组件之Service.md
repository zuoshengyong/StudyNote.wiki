1、什么是Service?
    
      Service是一个可以在后台执行长时间运行操作而不提供用户界面的应用组件。


2、Service的特点与用途？

     Service可由其他应用组件启动，且即使用户切换其他应用，服务仍可在后台继续运行，此外，组件可以绑定到服务，已与之交互；同时
     还可执行进程间通信（IPC）；服务可以处理网络事务、播放音乐、执行文件I/O或者内容提供程序交互等。

3、Service的启动方式？

      startService：当应用组件（activity）通过调用startService启动服务；服务启动后可在后台无限期运行，即使启动服务的组件已被销毁
                    也不受影响。
      bindService:应用组件通过bindService绑定到服务时，服务即处于绑定状态；绑定服务提供了一个客户端--服务端接口，允许组件与服务
                  进行交互、发送请求、获取结果，甚至是利用进程间通信（IPC）等操作。

4、生命周期方法

         onCreate:首次创建服务，服务已运行时，则不会再调用；
         onStartCommand:当另一个组件（activity）通过startService请求启动时调用；当服务工作完成时，需要手动通过stopSelf或
                        stopService来停止服务。
         onBind：当另一个组件调用bindService与服务绑定时；
         onDestroy:服务不再使用且将被销毁时调用；可在此方法中清理所有资源，如线程、注册的监听器、接收器等。

         使用context.startService启动service会经历：
              context.startService--->onCreate--->onStart--->Service running--->context.stopService
              ---->onDestroy--->Service stop
         使用context.bindService启动service会经历：
              context.bindService--->onCreate--->onBind--->Service running--->onUnbind--->onDestroy-->Service stop
              onBind将返回给客户端一个IBind接口实例，IBind允许客户端回调服务的方法，比如得到Service允许状态或其他操作，此时
              调用者会和Service绑定在一起，若context退出了，service就会调用onUnbind-->onDestroy相应退出。
              （onBind方法只会调用一次）

5、Service必须在清单文件中注册。