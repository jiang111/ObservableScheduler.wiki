###关于Schedules

你可以通过调用Schedules类下的几个常用配置方法来对项目进行配置.
```java
Schedules.init() //可对工作线程的线程池数量进行配置。
Schedulers.setWorkScheduler() //可对工作线程的线程类进行配置
Schedulers.setMainScheduler() //可对主线程的线程类进行配置
```

>*  Scheduler类是线程的基类，如果你想自己定义scheduler的话，需要继承该类,并重写两个方法。
>*  WorkScheduler为默认配置的工作线程的类
>*  MainScheduler为默认配置的主线程的类

项目中的Schedules可以理解为一个工具类，如果你有更好的线程管理方案，可以直接用自己的方案，只要你的线程类是继承Scheduler,即可，当然，好的东西是可以分享的，麻烦你要是有好的线程管理方案的话，欢迎提交。