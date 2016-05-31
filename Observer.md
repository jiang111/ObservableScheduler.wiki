Observer 为订阅者的基类，该类提供了四个回调方法，分别是:
```java
    void notifyData(T t);  //回调数据
    void error(Throwable t); //出错走的回调
    void onStart();   //开始订阅之后走的回调
    void onAfter();  //该方法不管是走notifyData,或者是走error，
                  //都会在最后回调该方法 (回调的时机在notifyData或者error 之后，一直在考虑到底是之前回调还是之后回调)
```

为了更方便使用，还提供了Subscriber和Action两个子类  <br />
Subscriber 只需要实现以下方法：
```java
    public abstract void notifyData(T t);
    public abstract void error(Throwable t);
```

Action 只需要实现以下方法：
```java
    public abstract void notifyData(T t);
```
