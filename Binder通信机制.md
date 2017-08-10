1、什么是Binder？

     Binder是android中一个类，它继承了IBinder接口；是android系统跨进程通信机制之一（IPC）;

2、android系统中已经有管道、system V IPC 、Socket等IPC手段，为什么还使用Binder呢？

      Binder基于Client-Server通信模式，传输过程只需一次拷贝，具有其他IPC机制不可比拟的传输性能；
      同时为发送添加UID/PID身份验证，安全性高。

3、Binder通信模型

      Binder框架定义四个角色：Server（服务器）、Client（客户终端）、ServiceManager（服务管理者，类似DNS,运行于用户空间）
      和Binder驱动（运行于内核空间，类似于路由器）

4、Java层基本概念

      IInterface:里面封装了IBinder对象，代表远程server对象具有什么能力
      IBinder:一个接口，代表一种跨进程传输的能力；
      Binder：Binder本地对象，BinderProxy是Binder类的一个内部类，它代表远程进程的Binder对象的本地代理，两个类都集成IBinder;
              具有跨进程传输的能力；
      Stub：一个静态内部类，这个类集成Binder，是一个Binder本地对象，实现了IIterface接口。