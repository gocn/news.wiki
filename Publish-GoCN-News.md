新闻发布流程
-------------

```mermaid
graph TD
    A[今天轮到的负责人] --> B(收集新闻)
    B --> C(选择质量最优的5个文章作为当日新闻)
    C --> D(验证文章是否有重复发过)
    D --> |是| C
    D --> |否| E(发布到群里进行review)
    E --> |未通过| C
    E --> |通过| F(发布新闻至GoCN和GitHub)
    F --> G(新闻同步至审核群和各社交平台)
    G --> H(通知明天的负责人)
    H --> I[结束]
```

### 新闻来源参考

1. [Reddit](https://www.reddit.com/r/golang/new)
2. [开发者头条](https://toutiao.io)
3. [rightrelevance](https://www.rightrelevance.com/search/articles?view=trending&orderBy=relevance&query=go%20programming%20language&days=2&taccount=goprogrram)
4. [小黑的聚合](http://119.28.128.247:49999/news)
5. [Medium](https://medium.com/tag/golang/latest)
6. 你喜欢的各种来源(个人博客/微信公众号 etc...)

> 如果文章为纯转载（不包含翻译），应选择原文作为发布内容而不是转载地址
>
> 优先选择 Go 相关的内容，其次 k8s，docker ，微服务相关等。尽量不要内容太简单太入门，比如《如何使用 channel》

每日新闻格式
------------

```
GoCN 每日新闻 (2020-04-27)

编号+.+空格+标题+空格+链接地址
1. MOSN源码解析-路由 https://gocn.vip/topics/10317

编辑: {{TODO}}
订阅新闻: http://tinyletter.com/gocn
招聘专区: https://gocn.vip/jobs
GoCN 归档：https://gocn.vip/topics/{{TODO}}
```

> 备注
> 新闻条数：5
> 需要修改的部分：标题日期、编辑、归档

### 新闻发布方式

1. 打开 [https://gocn.vip/topics/new](https://gocn.vip/topics/new)
2. 编写新闻内容
3. 点击上方“发布”按钮    ![](https://user-images.githubusercontent.com/363344/201042821-c4db0273-d7ef-44bd-a7b6-43e4e5f00512.png)
4. 选择对应分区“每日新闻”    ![](https://user-images.githubusercontent.com/363344/201042518-a4fb1a43-d626-4013-aee0-b08370d251d3.png)

### 新闻实例

```
GoCN每日新闻(2019-03-26)

1. Dave Cheney - Absolute Unit (Test) : https://www.youtube.com/watch?v=UKe5sX1dZ0k
2. 使用 Go 和 Flutter 搭建 App：https://divan.dev/talks/2019/gdgbcn/FlutterGomobile.pdf
3. Istio 基础：https://medium.com/devopslinks/microservices-mesh-part-ii-istio-basics-b9c343594a05
4. 谷歌开源 k8s 原生 CI/CD 构建框架 Tekton：https://mp.weixin.qq.com/s/zP1u8ulwtIVbPOlnK4ttjQ
5. 打造高效的工作环境 - SHELL 篇：https://coolshell.cn/articles/19219.html

* 第五届GopherChina大会门票 https://www.bagevent.com/event/gocn5th

编辑: 薛锦
订阅新闻: http://tinyletter.com/gocn
招聘专区: https://gocn.vip/jobs
GoCN归档: https://gocn.vip/question/3221
```

备注：发布GitHub时，格式需要处理一下
> GoCN每日新闻(2019-03-26) => ## GoCN每日新闻(2019-03-26)\
> 编辑 => * 编辑 (或 - 编辑)\
> 订阅新闻 => * 订阅 (或 - 订阅)\
> 招聘专区 => * 招聘专区 (或 - 招聘专区)\
> GoCN归档 => * GoCN归档 (或 - GoCN归档)

### Github 实例

```
## GoCN每日新闻(2019-03-26)

1. Dave Cheney - Absolute Unit (Test) : https://www.youtube.com/watch?v=UKe5sX1dZ0k
2. 使用 Go 和 Flutter 搭建 App：https://divan.dev/talks/2019/gdgbcn/FlutterGomobile.pdf
3. Istio 基础：https://medium.com/devopslinks/microservices-mesh-part-ii-istio-basics-b9c343594a05
4. 谷歌开源 k8s 原生 CI/CD 构建框架 Tekton：https://mp.weixin.qq.com/s/zP1u8ulwtIVbPOlnK4ttjQ
5. 打造高效的工作环境 - SHELL 篇：https://coolshell.cn/articles/19219.html

* 第五届GopherChina大会门票 https://www.bagevent.com/event/gocn5th

- 编辑: 薛锦
- 订阅新闻: http://tinyletter.com/gocn
- 招聘专区: https://gocn.vip/jobs
- GoCN归档: https://gocn.vip/question/3221
```
