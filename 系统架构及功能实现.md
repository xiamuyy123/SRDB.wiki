# 基于JDK1.8的简单数据库

## 一、系统总体架构设计

### 1.系统架构

系统总体分为数据存储层、数据访问层、数据管理层、sql解析层、数据通信层五层。其架构图如下所示：

![](C:\Users\ywzq\Desktop\SRDB\文档\imgs\001.jpg.png)

其中数据存储层实现了数据、日志等文件的底层存储，数据访问层实现了对底层数据的组织，数据管理层实现了对表、版本、事务、索引的管理、sql解析层实现对sql语句的解析，数据通信层实现了客户端与服务端的通信。

#### 1.1 数据存储层

 系统的底层文件主要有.db、.xid、.bt、.log四个文件：

1）.db为数据存储的文件，以页面为单位读写；

2）.xid为事务文件，用于记录事务对应状态和事务id数；

3）.bt文件记录数据库中第一个表对应的uid，启动时读取该文件数据加载所有表元数据至内存中；

4）.log文件为日志记录文件

#### 1.2 数据访问层

该层分为两个小层：页面管理与数据项管理；

1）页面管理：该层实现了一个页面缓存，用于对页面进行操作，是该系统与数据源交互的基本单位，包括页面的读取和回源等操作；此外还实现了一个空闲页面列表，用于上层根据数据大小动态获取合适的空闲页面；

2）数据项管理：该层在页面的基础上细分数据粒度，以数据项（DataItem）为基本单位进行操作，为上层提供插入、读取等接口，并进行缓存；

#### 1.3 数据管理层

该层分为两小层：版本、事务、索引管理与表管理；

1）版本管理基于数据访问层实现，实现更小粒度的记录（Entry）存储，实现记录数据的多版本机制，提供可见性判断以及事务隔离功能实现；事务管理实现事务的创建、提交、撤销以及事务状态的判断；索引管理基于B+树实现索引树的创建、分裂、插入、查询等操作；

2）表管理基于版本、事务、索引管理实现，实现对表和字段的管理，以Entry格式存储表的元数据信息，提供对应表的增删改查、事务的开启、提交、撤销操作；

#### 1.4 sql解析层

该层实现对sql语句的分词及解析，将sql语句封装为对应的对象并交由下层执行；

#### 1.5 数据通信层

该层实现客户端与服务端的数据交互，对命令与数据进行编码解码以及Socket网络通信；

#### 1.6 架构细节

![](C:\Users\ywzq\Desktop\SRDB\文档\imgs\002.png)

### 2.数据组织结构

#### 2.1 总图

![](C:\Users\ywzq\Desktop\SRDB\文档\imgs\003.png)

#### 2.2 细节图

![](C:\Users\ywzq\Desktop\SRDB\文档\imgs\004.png)

## 二、缓存框架与 页面缓存

该数据库实现了页面（Page）、数据项（DataItem）、记录（Entry）的三级缓存，采用模板模式设计了一个LFU缓存框架，三者通过继承抽象父类的方式实现缓存的管理；

### 2.1 缓存框架

LFU的实现非常复杂，此处暂时只采用一种简单的方法实现，通过一个引用计数器记录资源的引用次数，引用为0并且为脏页则进行刷盘；

1）get方法，从缓存中获取资源

```java
protected T get(long key) throws Exception {
        while (true){
            lock.lock();
            //缓存有，直接返回
            if(cache.containsKey(key)){
                lock.unlock();
                T t = cache.get(key);
                references.put(key,references.get(key)+1);
                return t;
            }else{
                //缓存无
                //先上锁
                //有其他线程正在获取资源

                if(getting.contains(key)){

                    lock.unlock();
                    continue;
                    //没有其他线程正在获取资源
                }else{
                    //尝试获取该资源
                    if(maxResource>0&&count==maxResource){
                        throw Error.CacheFullException;
                    }
                    count++;
                    //设置为true
                    getting.add(key);
                    //获取资源
                    T t = null;
                    try{
                        t = getForCache(key);
                    }catch (Exception e){
                        //回滚
                        count--;
                        getting.remove(key);
                        lock.unlock();
                        throw e;
                    }
                    //放入缓存
                    cache.put(key,t);
                    //getting设为false
                    getting.remove(key);
                    references.put(key,1);
                    lock.unlock();
                    return t;

                }
            }

        }

    }
```

2）release方法，缓存资源释放

```java
    //强行释放缓存，先对引用-1，若为0则释放
    protected void release(long key){
        lock.lock();
        try{
            int ref = references.get(key)-1;

            //引用数为0（无人使用）
            if(ref==0){
                releaseForCache(cache.get(key));
                references.remove(key);
                cache.remove(key);
                count--;
            }else{
                references.put(key,ref);
            }
        }finally {
            lock.unlock();
        }

    }
```

3）抽象方法，需要子类重写实现

```java
    //资源不存在时获取
    protected abstract T getForCache(long key) throws Exception;

    //资源驱逐时的写回
    protected abstract void releaseForCache(T t);
```

### 2.2 页面缓存

页面缓存既实现了对数据源读写的操作，也对页面进行了缓存，通过继承缓存框架和实现页面接口的方式实现；

1）页面接口，定义了需要实现的方法

```java
public interface PageCache {
    public static final int PAGE_SIZE = 1 << 13;
    //创建新页面
    int newPage(byte[] data);
    //获取页面
    Page getPage(int pageNo) throws Exception;
    //获取页面数量
    int getPageNumber();
    //释放页面
    void release(Page page);
    //关闭缓存
    void close();
    //截断
    void truncateByPageNo(int maxPageNo);
    //刷盘
    void flushPage(Page page);
```

2）缓存实现类，实现接口中的方法和缓存框架的两个抽象方法

```java
public class PageCacheImpl extends AbstractCache<Page> implements PageCache {

    //缓存最少页面数
    private static final int MEM_MIN_LIM = 10;
    public static final String DB_SUFFIX = ".db";

    private Lock fileLock;
    private RandomAccessFile file;
    private FileChannel fc;

    //页面数
    private AtomicInteger pageNumbers;


    public PageCacheImpl(int maxResource, RandomAccessFile file, FileChannel fc) {
        super(maxResource);
        if(maxResource<MEM_MIN_LIM){
            Panic.panic(Error.MemTooSmallException);
        }
        long length = 0;
        try {
            length = file.length();
        } catch (IOException e) {
            Panic.panic(e);
        }
        this.file = file;
        this.fc = fc;
        this.fileLock = new ReentrantLock();
        this.pageNumbers = new AtomicInteger((int)length/PAGE_SIZE);
    }

    //从文件中获取数据
    @Override
    protected Page getForCache(long key) {
        int pageNo = (int)key;
        ByteBuffer byteBuffer = ByteBuffer.allocate(PAGE_SIZE);
        long offset = pageOffset(pageNo);
        //读阻塞
        fileLock.lock();
        try {
            fc.position(offset);
            fc.read(byteBuffer);
        } catch (IOException e) {
            Panic.panic(e);
        }finally {
            fileLock.unlock();
        }

        return new PageImpl(pageNo,byteBuffer.array(),this);
    }
    private long pageOffset(int pageNo){
        return (pageNo-1)*PAGE_SIZE;

    }
    //脏页刷盘
    @Override
    protected void releaseForCache(Page page) {
        if(page.isDirty()){
            this.flushPage(page);
            page.setDirty(false);
        }
    }

    @Override
    public int newPage(byte[] data) {
        int pageNo = pageNumbers.incrementAndGet();
        PageImpl page = new PageImpl(pageNo, data, null);
        this.flushPage(page);  // 新建的页面需要立刻写回
        return pageNo;
    }

    @Override
    public Page getPage(int pageNo) throws Exception {
        return super.get(pageNo);
    }

    @Override
    public void release(Page page) {
        super.release(page.getPageNumber());
    }

    @Override
    public void close() {
        super.close();
        try {
            fc.close();
            file.close();
        } catch (IOException e) {
            Panic.panic(e);
        }
    }

    @Override
    public void truncateByPageNo(int maxPageNo) {
        long maxLength = pageOffset(maxPageNo+1);
        try {
            file.setLength(maxLength);
        } catch (IOException e) {
            e.printStackTrace();
        }
        pageNumbers.set(maxPageNo);

    }
    @Override
    public int getPageNumber(){
        return this.pageNumbers.get();
    }

    //文件写，需要阻塞
    @Override
    public void flushPage(Page page) {
        int pageNo = page.getPageNumber();
        long offset = pageOffset(pageNo);
        fileLock.lock();
        try {
            fc.position(offset);
            fc.write(ByteBuffer.wrap(page.getData()));
            fc.force(false);
        } catch (IOException e) {
            Panic.panic(e);
        }finally {
            fileLock.unlock();
        }
    }
}

```



## 三、数据存储与管理

## 四、事务管理

## 五、版本管理

## 六、索引管理

## 七、死锁

## 八、表与字段