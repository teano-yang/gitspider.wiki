#项目分析
##简述
    基于java环境下的爬虫项目webmagic做的webapp，使用了springMvc作为框架，
    apache搜索框架Elastticsearch5.0作为数据持久层，并提供可用的GET api
    接口。
##Webmagic
    webmagic是一款由国人开发的sprider框架，提供了一定程度的封装，参考python
    环境下的爬虫，基本涵盖了所有可能被调用的方法。
```java
public class TestSpider{
    public static void run(String[] args){
        us.codecraft.webmagic.Spider = us.codecraft.webmagic.Spider.create();
}
}
```