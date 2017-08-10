1、什么是Broadcast Receiver?

         Broadcast Receiver是一个专注于接收广播通知信息，并做出对应处理的组件。


2、Broadcast Receiver的特点？

         它可拥有任意数量的广播接收器以及对所有感兴趣的通知信息以响应，所有的接收器都集成于BroadcastReceiver基类；
         它没有用户界面，但可启动一个activity来响应收到的消息，或者用NotificationManager创建一个Notification来
         通知用户。

3、Broadcast Receiver的分类？

      系统广播：如手机启动、系统时间、电量通知、拍照、网络变化等
      普通广播：开发者自定义
      有序广播：发出的广播被广播接收者按照先后顺序接收；sendOrderedBroadcast(intent)
      应用类广播：1）App应用内广播可理解为一种局部广播，即广播的发送者和接收者同属于一个App;
                 在广播发送和接收时，增设相应的权限用于权限认证；同时，发送广播时指定广播
                 广播接收器所在的包名（intent.setPackage(packageName)）;
                 2）使用封装好的LocalBroadcastManager类，使用方式与全局广播一样，只是注册、
                    取消广播接收器和发送广播时将参数的context变成了LocalBroadcastManager的
                    单一实例。
       粘性广播：API 21中已失效。

4、作用：
  
        1）用于监听（接收）应用发出的广播消息，并做出响应
        2）常见应用场景：不同组件之间通信（应用内或不同应用之间）；Android系统在
                        特定情况下与App之间的消息通信（电话呼入、网络可用等）；
                        多线程通信。

5、实现原理

         1）Android中的广播使用了设计模式中的观察者模式：基于消息的发布/订阅事件模型；
         2）因此，Android将广播的发送者和接收者极大程度解耦，使得系统能够方便集成，易于扩展。

         具体实现流程：
                     a）自定义广播接收者BroadcastReceiver，并重写onReceive方法；
                     b）通过Binder机制向ActivityManagerService进行注册；
                     c）广播发送者通过Binder机制向AMS发送广播；
                     d)AMS查找符合相应条件(IntentFilter/Permission等)的BroadcastReceiver，将
                       广播发送到BroadcastReceiver（一般情况是activity）相应的消息队列中；
                     e）消息循环执行拿到此广播，回调BroadcastReceiver中的onReceive方法。

           总结：广播发送者和接收者分别属于观察者模式中的消息发布者和订阅者，AMS属于中间的处理中心；
                广播发送者和接收者的执行是异步的，发出的广播不会关心有无接收者接收，也不确定接收者
                 何时才能接收到；
                对于不同类型的广播类型，不同的注册方法，具体实现会不同。

6、广播接收器注册方式

           静态注册：在清单文件中注册
           动态注册：绑定Activity的生命周期方法，在代码中注册：最好在onResume中注册在onPause中
                    注销，因为onPause在App死亡之前一定会被执行，从而防止内存泄漏。

7、静态注册于动态注册比较

           静态注册：常驻广播、不受任何组件的生命周期影响；缺点是耗电、占内存；一般用于时刻监听的广播
           动态注册：非常驻广播，灵活、跟随组件的生命周期变化，需要特定时刻监听广播

8、特别注意

         不同注册方式的广播接收器onReceive中context的返回值是不同的：
         静态广播：（全局+应用内广播）onReceive中context返回值是ReceiverRestrictedContext;
         全局动态注册：context返回的是Activity Context;
         应用内广播动态注册（LocalBroadcastManager）：context返回值是Application Context
         应用内广播的动态注册（非LocalBroadcastManager方式）：context返回的是Activity Context


