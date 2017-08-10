1、什么是ContentProvider?

       内容提供者，是四大组件之一。android提供一些主要数据类型的ContentProvider，如音频、视频、图片、私人通讯录等查询。

2、作用

      进程间进行数据交互、共享，级跨进程通信。

3、原理

       ContentProvider的底层采用Android中的Binder机制进行跨进程通信，实现数据的交互与共享。

4、具体使用

       4.1 统一资源标识符（URI）:唯一标识ContentProvider和其中的数据；外界进程通过URI找到对应的ContentProvier和其中的数据，
                               再进行数据操作。
           自定义URI=content://com.carson.provider/user/1
                    主题（Scheme）:ContentProvider的URI前缀
                    授权信息（Authority）:ContentProvider的唯一标识符
                    表名（Path）:ContentProvider指向数据库中的某个表名
                    记录（ID）:表中的某个记录

        4.2 MIME数据类型：指定某个扩展名的文件用某种应用程序来打开，如指定.html文件采用text应用程序打开等
        4.3 ContentProvider类：
                             ContentProvider主要以表格形式组织数据，主要方法包括：添加、删除、获取、修改
                             ContentProvider类不会直接与外部进行交互，而是通过ContentResolver类。
        4.4 ContentResolver类：
                             统一管理不同ContentProvider间的操作：通过URI即可操作不同的ContentProvider中的数据；
                                                                外部进程通过ContentResolver类实现与ContentProvider交互。
        4.5 ContentUris类：
                          操作URI，核心方法withAppendedId parseId
        4.6 UriMatcher类：
                         在ContentProvider中注册URI，根据URI匹配ContentProvider中对应的数据表。
        4.7 ContentObserver类：
                             内容观察者，观察Uri引起ContentProvider中的数据变化和通知外界数据访问者。

5、优点

      5.1 安全：ContentProvider为应用间数据提供了一个安全的环境：允许把自己的应用数据根据需求开放给其他应用，
               进行增、删、改、查，而不同担心因直接开放数据库权限而带来的安全问题。
      5.2 访问简单、高效：解耦底层数据的存储方式，同时访问方式是统一的。
                           