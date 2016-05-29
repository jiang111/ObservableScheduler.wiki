###关于Schedules

你可以通过调用Schedules类下的几个常用配置方法来对项目进行配置.
```java
Schedules.init() //可对工作线程的线程池数量进行配置。
Schedulers.setWorkScheduler() //可对工作线程的线程类进行配置
Schedulers.setMainScheduler() //可对主线程的线程类进行配置
```

### Scheduler类是线程的基类，如果你想自己定义scheduler的话，需要继承该类,并重写两个方法。
### WorkScheduler为默认配置的工作线程的类
### MainScheduler为默认配置的主线程的类