1、什么是Activity?
   
      Activity是用户接口程序，它会提供给用户交互式的接口功能，是Android应用程序的基本功能单元。

2、Activity可以与用户进行交互，那它有界面吗？

     Activity本身是没有界面的，而是通过其创建一个Window窗口，通过setContentView接口将UI放到Activity创建的window窗口上
     而使得activity有界面了。

3、Activity的生命周期是什么以及为什么需要有生命周期？

    3.1 onCreate：Activity第一次创建，可在此方法中完成activity初始化工作；
    3.2 onStart：该方法触发时Activity变为可见状态
    3.3 onResume：此Activity正在与用户进行交互
    3.4 onPause：当正在与用户交互的activity因其他activity需要前台运行或者某个dialog或window部分遮住当前activity时触发；
    3.5 onStop：此方法触发时activity不可见，activity被销毁或者另一个activity将其覆盖会触发；
    3.6 onDestroy：在activity被销毁前调用，这是Activity将收到的最后调用。
    3.7 onRestart:在activity已经停止并即将再次启动前调用，始终后接onStart。

4、一个Activity的启动顺序？
   
      onCreate--->onStart--->onResume
      当另一个activity启动时：
      第一个activity onPause--->第二个Activity onCreate--->onStart--->onResume---->第一个Activity onStop
      当返回到第一个activity时：
      第二个activity onPause--->第一个activity onRestart--->onStart--->onResume--->第二个activity onStop-->onDestroy

5、一个activity的销毁顺序是什么？


     情况一：onPause--> 《Process Killed》
     情况二：onPause-->onStop---> 《Process Killed》
     情况三：onPause--->onStop--->onDestroy

6、什么是Activity栈？
 

     用以控制activity不同生命状态的LIFO（后进先出）的堆栈，当前与用户进行交互的activity位于activity栈的栈顶。

7、Activity的四种启动模式？
 

     standard:标准模式，调用一次startActivity就会创建一个新的实例；
     singleTop：栈顶模式，若一个activity实例位于activity栈的栈顶，那么再次startActivity调用它时就不会创建新实例；
     singleTask:调用该模式的activity时只会创建一个实例，再次调用它时不会创建新实例，同时它上面的activity会被销毁；
     singleInstance：跟singleTask基本相同，但该模式的activity会单独位于一个任务栈。

8、四种启动模式的区别？


     8.1 所属task的区别：
       一般情况下，standard和singleTop的activity的目标task，和收到的intent的发送者在同一个task内，
       相当于谁调用它就跟谁在同一个task内。除非intent包括参数FLAG_ACTIVITY_NEW_TASK,则会启动到别的task里；
       singleTask和singleInstance总是要把启动的activity作为一个task的根元素，它们不会被启动到一个其他的task里。
     8.2 是否允许多个实例：
       standard和singleTop可以被实例化多次，并且是可以存在于不同的task中，这种实例化时的一个task可以包括一个activity
       的多个实例；
       singleTask和singleInstance则限制只生成一个实例，并且在task的根元素。singleInstance独占一个task，其他activity
       不能存在于那个task中。

9、onDestroy和finish的区别是什么？
  

       finish：在你的activity动作完成时，或者activity需要关闭时调用此方法。当此方法调用时，系统只是将最上面的activity移出了
             activity栈，并没有及时调用onDestroy方法，其占用的资源也没有及时释放。因为移出了栈，所以当点击Back键时，也就
             看不到此页面了；
       onDestroy:系统销毁这个activity的实例在内存中占据的空间；在activity的生命周期中，onDestroy方法是生命的最后一步，
               资源空间等就被回收了，当重新进入此页面时必须重新onCreate来创建。

10、所有的activity必须在Manifest.xml清单文件中注册。
    