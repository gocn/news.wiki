新闻发布流程
-------------

```mermaid
graph TD
    A[今天轮到的负责人] --> B(收集新闻)
    B --> C(选择质量最优的5个文章作为当日新闻)
    C --> D(验证文章是否有重复发过)
    D --> |是| C
    D --> |是| E(发布到群里进行review)
    E --> |未通过| C
    E --> |通过| F(发布新闻至GoCN和GitHub)
    F --> G(新闻同步至群内)
    G --> H(通知明天的负责人)
    H --> I(结束)
```

```
1. 从以下网址中选择5个技术文章，整理成文

    1.1. https://www.tuicool.com/topics/11080084
    1.2. https://www.reddit.com/r/golang/
    1.3. http://www.rightrelevance.com/search/articles?view=trending&orderBy=relevance&query=go%20programming%20language&days=2&taccount=goprogrram
    1.4. https://toutiao.io/
    1.5. http://119.28.128.247:49999/news

2. 发送到`微信新闻小组`,进行review
3. 发布到`gocn.io`, 获取地址， 添加`GoCN归档`
4. 发到微信群方便转发其他群
5. 发布微博
```
备注：
> 收集=> 查重 => Review(新闻小组) => GoCN => Github => 社群(QQ|Wechat) => Weibo

格式如下：
------------
```
GoCN 每日新闻 (2020-04-27)

编号+.+空格+标题+空格+链接地址
1. MOSN源码解析-路由  https://gocn.vip/topics/10317

编辑: {{TODO}}
订阅新闻: http://tinyletter.com/gocn
招聘专区: https://gocn.vip/jobs
GoCN 归档：https://gocn.vip/topics/{{TODO}}
```
备注
> 新闻条数：5\
> 需要修改的部分：标题日期、编辑、归档

新闻实例
-------------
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

Github 实例
--------------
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
