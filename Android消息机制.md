1、定义

    android提供的一套消息传递机制

2、作用

     用于实现子线程对UI线程的更新，实现异步消息的处理： 
     - 在新启动的线程中发送消息 
     - 在主线程中获取并处理信息

3、为什么要用Handler

     在安卓开发中： 
     - 为了保证Android的UI操作是线程安全的，Android规定了只允许UI线程修改Activity里的UI组件； 
     - 但在实际开发中，必然会用到多个线程并发操作UI组件，这又将导致UI操作的线程不安全

     所以问题在于：如何同时满足： 
     - 保证线程安全 
     - 使多个线程并发操作UI组件

     Handler消息传递机制就是解决这个问题的。

4、相关概念

     主线程（UI线程） 
     - 定义：当程序第一次启动时，Android会同时启动一条主线程(Main Thread) 
     - 作用：主线程主要负责处理与UI相关的事件，所以主线程又叫UI线程

     子线程则负责一些比较耗时的操作(联网、取数据、SD卡数据加载等操作)，而主线程和子线程之间的通信,就是要靠Handler了。

     Message 
     - 定义：消息，理解为线程间通讯的数据单元（Handler接受和处理的消息对象。）

     例如后台线程在处理数据完毕后需要更新UI，则可发送一条包含更新信息的Message给UI线程

     Message Queue 
     - 定义：消息队列 
     - 作用：用来存放通过Handler发过来的消息，按照先进先出执行

     Handler 
     - 定义：Handler是Message的主要处理者 
     - 作用：负责将Message添加到消息队列&处理Looper分派过来的Message

     Looper 
     - 定义：循环器，扮演Message Queue和Handler之间桥梁的角色
     作用：主要负责消息循环：循环取出Message Queue的Message；消息派发：将取出的Message交付给相应的Handler 
     每个线程中只能拥有一个Looper,但是一个Looper可以和多个线程的Handler绑定起来，也就是说很多个线程可以往一个Looper所持有的
     MessageQueue中发送消息。这就给我们提供了线程之间通信的可能。 
     Handler在创建的时候可以显示指定Looper，这样在Handler在调用sendMessage()投递消息的时候会将消息添加到指定的Looper里面的
     MessageQueue。如果不指定Looper，Handler默认绑定的是创建它的线程的Looper。