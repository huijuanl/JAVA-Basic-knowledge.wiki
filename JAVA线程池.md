线程池
--

JDK1.8中线程池类的构造函数如下:
```
 public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue) {
        this(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue,
             Executors.defaultThreadFactory(), defaultHandler);
    }
```

讲一下线程池的各个参数的含义和实现原理
--
构造参数比较多，一个一个说下：
> corePoolSize线程池中的核心线程数

> maximumPoolSize线程池中的最大线程数

> keepAliveTime线程池中的线程存活时间（准确来说应该是没有任务执行时的回收时间，后面会分析）

> unit时间单位

> workQueue来不及执行的任务存放的阻塞队列

> threadFactory新建woker线程（注意不是我们提交的任务）是进行一些属性设置，比如线程名，优先级等等，有默认实现。

> handler 任务拒绝策略，当运行线程数已达到maximumPoolSize，队列也已经装满时会调用该参数拒绝任务，有默认实现。


参考链接
--
链接：https://www.jianshu.com/p/5df6e38e4362

