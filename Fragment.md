1、定义

      Fragment是Activity的界面中一部分或一种行为。

2、Fragment的特点

           2.1 把Fragment认为是模块化的一段activity；
           2.2 它具有自己的生命周期，接收自己的事件，并可以在acitivty运行时被添加或删除；
           2.3 Fragment不能独立存在，必须嵌入到activity中，且Fragment的生命周期直接受所在的acitivity的影响。

3、Fragment的作用：主要为了支持更动态、更灵活的界面设计（从3.0开始引入）
             优点：
                 a)能够将actiivity分离成多个可重用的组件，每个都有它自己的生命周期和UI;
                 b)能轻松创建动态灵活的UI设计，适应不同的屏幕尺寸；
                 c)是一个独立模块，紧紧与activity中绑定在一起，可在运行中动态移除、加入、交换等；
                 d)解决activity间切换不流畅的问题；
                 e)代替tabactivity做导航，且只在需要时才加载fragment，提高了性能。
           

4、Fragment的生命周期

           onAttach：Fragment和activity建立关联时调用（获得activity的传递的值）
           onCreateView:为fragment创建视图（加载布局）时调用
           onActivityCreated:当activity中的oncreate方法执行完毕后调用
           onDestroyView:fragment中布局被移除时调用
           onDetach:fragment和activity解除关联时调用

5、fragment添加方式

           静态添加：xml布局中添加
           动态添加：通过FragmentManager添加

6、什么是Fragment的回退栈？

           fragment的回退栈是用来保存每一次fragment事务发生的变化，如果你将fragment任务添加到回退栈，
           当用户点击返回按钮时，将看到上一次保存的fragment，一旦fragment完全从回退栈中弹出，用户再次
           点击返回键时，则退出当前的activity.

7、Android的Fragment中onActivityResult不被调用的终极解决方案

        7.1、检查该fragment所属的activity中，是否重写了onActivityResult方法，如果是，请确保写了super.onActivityResult方法；
        7.2、检查fragment中的startActivityForResult的调用方式，请不要使用getActivity.startActivityForResult，而是直接使用
             startActivityForResult;
        7.3 如果在fragment中嵌套fragment，或者在ViewPager中展示Fragment等情况，解决办法是写一个BaseActivity集成FragmentActivity
            ,重写onActivityResult---->handleResult(fragment frag,int requestCode,int resultCode,Intent data)
             递归调用

8、getActivity引用空指针问题：在fragment中存在网络请求的耗时操作，内存泄漏

9、fragment重叠问题；

10、DialogFragment show问题
