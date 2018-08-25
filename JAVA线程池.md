线程池的作用
--
> 线程池作用就是限制系统中执行线程的数量。 
> 根据系统的环境情况，可以自动或手动设置线程数量，达到运行的最佳效果；少了浪费了系统资源，多了造成系统拥挤效率不高。用线程池控制线程数量，其他线程排 队等候。一个任务执行完毕，再从队列的中取最前面的任务开始执行。若队列中没有等待进程，线程池的这一资源处于等待。当一个新任务需要运行时，如果线程池 中有等待的工作线程，就可以开始运行了；否则进入等待队列。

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
https://www.jianshu.com/p/5df6e38e4362

https://blog.csdn.net/u011974987/article/details/51027795

