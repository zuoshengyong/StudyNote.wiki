一、布局优化
    
     删除无用的控件或者层级，有选择的使用ViewGroup;减少使用RelativeLayout，多使用LinearLayout、include、ViewStub和merge标签。

二、绘制优化
      
      View的onDraw方法中避免执行大量操作；
      1、避免创建局部新对象；
      2、避免做耗时操作。

三、内存泄漏优化
      
      1、静态变量导致内存泄漏：如静态变量中传入Activity对象，如非必须使用activity对象，一般传入getApplicationContext即可；
      2、单例模式导致内存泄漏：常用注册监听时传入本类对象，但未执行解注册操作；
      3、属性动画导致内存泄漏：Activity页面中使用一类无限循环的动画，在activity销毁时未及时cancel掉；

四、ListView和Bitmap优化
     
     1、ListView：用ViewHolder避免在getView中执行耗时操作；根据滑动状态来控制执行任务，如图片加载等；开启硬件加速器；
     2、Bitmap:通过BitmapFactory.Options来根据需求对图片进行采样；

五、线程优化
    
      1、尽量采用线程池，避免程序中存在大量Thread：线程池可避免线程创建和销毁带来的性能消耗，且能有效控制线程最大并发数量；
      避免因大量线程相互抢占资源而导致阻塞现象；

六、程序执行效率
    
    1、尽量避免使用Enum枚举，而用静态常量类代替；
    2、尽量使用增强for循环；
    3、谨慎使用第三方library
    4、使用proGuard剔除不必要代码
    5、避免内部调用Get或Set方法；
    6、避免使用Float类型：Float类型的存取速度为int类型的一半
    7、尽量使用软引用和软应用，避免使用强引用；