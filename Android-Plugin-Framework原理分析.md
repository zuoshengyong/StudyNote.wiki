1、插件APK的class加载

    通过构建插件的DexClassLoader来加载apk中的类，DexClassLoader的parent为宿主程序的ClassLoader，即可将宿主和插件程序的class贯通；
    若为独立插件，将parent设置为宿主ClassLoader的parent,可隔离宿主class和插件class，此时宿主和插件可有同名class.

2、插件APK的Resource
   
    直接构造插件apk的AssetManager和Resource对象即可，需注意的是，通过addAssetPath方法添加资源时，需要同时添加插件程序和
    宿主程序的资源，以及依赖的资源；这样可以将Resource合并到一个Context里面去，解决资源访问需要切换上下文的问题。

3、插件apk中资源id冲突

    完成上述第二点后，宿主程序资源id和插件程序资源id可能重复而存在冲突，因此如何解决资源id冲突呢？
    我们知道，资源id是在编译时生成的，其生成规则是0xPPTTNNNN；
    
    PP段：用来标记apk的，默认情况下系统资源PP是01f，应用程序的PP是07f；
    
    TT段：用来标记资源类型的，比如图片、布局等，相同的类型的TT值相同，但同一个TT值不代表就是同一种资源，例如
    这次编译时可能使用03作为layout的TT，但下次编译时可能使用06作为TT的值，具体哪个值，实际上和当前APP使用的资源
    类型的个数相关联的；
    
    NNNN:表示某种资源类型的资源id，默认从1开始，依次累积。
    
    方法一：那么要解决资源id冲突问题，就可以从TT的值开始，只要将每次编译时的TT值固定，那么就可使得资源id达到分组的效果，
    从而避免重复。例如将宿主程序的layout资源的TT固定为33,将插件程序资源的layout的TT值固定为03（也可不做处理）；
    固定资源的TT值的办法非常简单，提供一份public.xml，在public.xml中指定什么资源类型以什么TT值开头即可。
    方法二：通过定制过的aapt在编译插件时指定id范围来解决冲突（For-gradle-with-aapt分支采用的方案），此方案
            需要替换sdk原生的aapt,且要区分多平台，buildTools版本更新后需同步升级aapt。

4、插件apk的Context和LayoutInflater

     构造一个Context对象即可，具体的Context实现参考PluginContextTheme.java，关键是要重写几个获取资源、主题的方法，
     以及重写getClassLoader方法，再从构造出来的Context中获取LayoutInflater
    