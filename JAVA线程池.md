new Thread的弊端
--

> a. 每次new Thread新建对象性能差。 

> b. 线程缺乏统一管理，可能无限制新建线程，相互之间竞争，及可能占用过多系统资源导致死机或oom。 

> c. 缺乏更多功能，如定时执行、定期执行、线程中断。

线程池的作用
--
> 线程池作用就是限制系统中执行线程的数量。 

> 根据系统的环境情况，可以自动或手动设置线程数量，达到运行的最佳效果；少了浪费了系统资源，多了造成系统拥挤效率不高。用线程池控制线程数量，其他线程排 队等候。一个任务执行完毕，再从队列的中取最前面的任务开始执行。若队列中没有等待进程，线程池的这一资源处于等待。当一个新任务需要运行时，如果线程池 中有等待的工作线程，就可以开始运行了；否则进入等待队列。

 <div align=center><img width="600" height="300" src="https://github.com/huijuanl/MarkdownPhotos/blob/master/%E7%BA%BF%E7%A8%8B%E6%B1%A0%E6%A1%86%E6%9E%B6.png?raw=true"/></div>


```
   java.util.concurrent.Executor, java.util.concurrent.ExecutorService, java.util.concurrent. Executors 这三者均是 Java 

Executor 框架的一部分，用来提供线程池的功能。因为创建和管理线程非常心累，并且操作系统通常对线程数有限制，所以建议使用线程池来并发执行

任务，而不是每次请求进来时创建一个线程。使用线程池不仅可以提高应用的响应时间，还可以避免"java.lang.OutOfMemoryError: unable to 

create new native thread" 之类的错误。
```

Executor, ExecutorService, 和 Executors 最主要的区别是 Executor 是一个抽象层面的核心接口

* Executor

```
public interface Executor {
    void execute(Runnable command);
}

```

* ExecutorService

ExecutorService 接口 对 Executor 接口进行了扩展，提供了返回 Future 对象，终止，关闭线程池等方法。当调用 shutDown 方法时，线程池会停
止接受新的任务，但会完成正在 pending 中的任务。

```
public interface ExecutorService extends Executor {
	void shutdown();
	<T> Future<T> submit(Callable<T> task);
	<T> Future<T> submit(Runnable task, T result);
	<T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks, long timeout, TimeUnit unit) throws InterruptedException;
}
```

* Executors 是一个工具类，类似于 Collections。提供工厂方法来创建不同类型的线程池

```
public class Executors {
    public static ExecutorService newFixedThreadPool(int nThreads) {
        return new ThreadPoolExecutor(nThreads, nThreads, 0L, TimeUnit.MILLISECONDS,new LinkedBlockingQueue<Runnable>());
        }
        
     public static ExecutorService newCachedThreadPool() {
        return new ThreadPoolExecutor(0, Integer.MAX_VALUE, 60L, TimeUnit.SECONDS, new SynchronousQueue<Runnable>());
        }
}
```
比较重要的几个类：

> ExecutorService： 真正的线程池接口。

> ScheduledExecutorService： 能和Timer/TimerTask类似，解决那些需要任务重复执行的问题。

> ThreadPoolExecutor： ExecutorService的默认实现。

> ScheduledThreadPoolExecutor： 继承ThreadPoolExecutor的ScheduledExecutorService接口实现，周期性任务调度的类实现。

要配置一个线程池是比较复杂的，尤其是对于线程池的原理不是很清楚的情况下，很有可能配置的线程池不是较优的，因此在Executors类里面提供了一些静态工厂，生成一些常用的线程池。

Java 四种线程池
--
Java通过实现Executors类提供四种线程池，分别为：

> ①new SingleThreadExecutor
> 单个线程的线程池，即线程池中每次只有一个线程工作，单线程串行执行任务

> ②new FixedThreadExecutor(n)
> 固定数量的线程池，没提交一个任务就是一个线程，直到达到线程池的最大数量，然后后面进入等待队列直到前面的任务完成才继续执行

> ③new CacheThreadExecutor（推荐使用）
> 可缓存线程池，当线程池大小超过了处理任务所需的线程，那么就会回收部分空闲（一般是60秒无执行）的线程，当有任务来时，又智能的添加新线程来执行。

> ④new ScheduleThreadExecutor
> 大小无限制的线程池，支持定时和周期性的执行线程

 <div align=center><img width="400" height="600" src="https://github.com/huijuanl/MarkdownPhotos/blob/master/%E7%BA%BF%E7%A8%8B%E6%B1%A0%E6%A1%86%E5%9B%BE2.png?raw=true"/></div>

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

线程池处理流程
--


 <div align=center><img width="600" height="400" src="https://github.com/huijuanl/MarkdownPhotos/blob/master/%E7%BA%BF%E7%A8%8B%E6%B1%A0%E5%A4%84%E7%90%86%E6%B5%81%E7%A8%8B.png?raw=true"/></div>

     
从上面的分析中，我们可以看出线程池运行的4个阶段：

>(1)：poolSize < corePoolSize，则直接创建新的线程(核心线程)来执行当前提交的任务；

>(2)：poolSize = corePoolSize，并且此时阻塞队列没有满，那么会将当前任务添加到阻塞队列中，如果此时存在工作线程(非核心线程)的话，那么会由工作线程来处理该阻塞队列中的任务，如果此时工作线程数量为0的话，那么会创建一个工作线程(非核心线程)出来；

>(3)：poolSize = corePoolSize，并且此时阻塞队列已经满了，那么会直接创建新的工作线程(非核心线程)来处理阻塞队列中的任务；

>(4)：poolSize = maximumPoolSize，并且此时阻塞队列也满了的话，那么会触发拒绝机制，具体决绝策略采用的是什么就要看我们创建ThreadPoolExecutor的时候传入的RejectExecutionHandler参数了

参考链接
--
https://www.jianshu.com/p/5df6e38e4362

https://blog.csdn.net/u011974987/article/details/51027795

https://www.cnblogs.com/aspirant/p/6920418.html

https://blog.csdn.net/hzw19920329/article/details/52372348