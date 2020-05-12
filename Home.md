
![](https://img-blog.csdnimg.cn/20191224174610696.jpg?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2ZhbmppYW5oYWk=,size_16,color_FFFFFF,t_70)
- ==Scrapy Engine（引擎）==
    - 总指挥： 负责数据和信号的在不同模块之间的传递（Scrapy已经实现）
- ==Scheduler（调度器）==
    - 一个队列， 存放引擎发过来的request请求（Scrapy已经实现）
- ==Downloader（下载器）==
    - 下载把引擎发过来的requests请求，并发回给引擎（Scrapy已经实现）
- ==Spider（爬虫）==
    - ==处理引擎发来的response，提取数据， 提取url， 并交给引擎（需要手写）==
- ==Item Pipeline（管道）==
    - ==处理引擎传过来的数据， 比如存储（需要手写）==
- ==Downloader Middlewares(下载中间件)==
    - ==可以自定义的下载扩展，比如设置代理， 请求头，cookie等信息==
- ==Spider Middlewares（中间件）==
    - ==可以自定义requests请求和进行response过滤==