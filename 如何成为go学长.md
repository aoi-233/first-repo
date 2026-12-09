# 如何成为go学长

# week1  前置准备

> **Markdown**是一种**轻量级标记语言，**用于快速编写结构化的文本内容。非常适合写文档或笔记。
> 
> 

建议养成沉淀文档的习惯，不管是作为个人知识库还是单纯记录自己的思考和日常都可以的。

请不要失去你的写作能力，这在ai时代十分可贵。🫡

- 云端：飞书云文档

- 本地：Typora或者[obsidian](https://obsidian.md/)

[Typora\_1\.4\.8\.7z](图片和附件/Typora_1.4.8.7z)

### 版本控制

> **GitHub**是一个基于**Git**的**代码托管与协作平台**，主要用于软件开发和版本控制。它让我们在云端存储、管理、协作和发布代码。
> 
> 

目前来说，对于git操作建立大致认识即可，更多的问题可能会在以后的实践里遇到和解决

|github注册|[GitHub](https://github.com/)|
|---|---|
|什么是git？|[git学习](https://git-scm.com/cheat-sheet)|
|git快速入门|[B站【GeekHour】快速入门](https://www.bilibili.com/video/BV1HM411377j/?vd_source=759f1069246293fdd4f23942f4b0d991)|
|在线练习|[Learn Git Branching](https://learngitbranching.js.org/?locale=zh_CN)|
|commit规范|[git commit规范](https://www.conventionalcommits.org/zh-hans/v1.0.0/)|

一个有趣的任务：尝试使用github pages搭建简单的个人博客页面

可以作为markdown语法和git操作的小练习，推荐采用Jekyll方案，十分方便快捷

具体参考：

[GitHub 页面快速入门 \- GitHub 文档](https://docs.github.com/zh/pages/quickstart)

[关于 GitHub Pages 和 Jekyll \- GitHub 文档](https://docs.github.com/zh/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll)

### 语法巩固

以下属于经典教程，但可能内容已经有点老旧了，如有冲突请以新版[官方文档](https://go.dev/doc/)为准

- [《The way to Go》](https://www.kancloud.cn/kancloud/the-way-to-go/72432)

- [《go圣经》](https://www.kancloud.cn/hartnett/gopl-zh/126045) （语言相对晦涩但内容权威，推荐配合ai解读）

主要内容：

1. The way to go的第二部分第7章

2. go圣经的第四章

### 拓展学习

- [静态语言和动态语言的区别](https://juejin.im/entry/5c7373426fb9a049bd42eff4)

- [值传递 VS 引用传递](https://goinbigdata.com/golang-pass-by-pointer-vs-pass-by-value/)

- [Golang 需要避免踩的 50 个坑](https://juejin.im/post/6844903816018542600)

## 主线任务

1. 注册GitHub、ChatGPT账号并成功访问

2. 学习Markdown的写法，重点关注代码块、多级标题、数字/圆点列表、加粗、删除线\.\.\.\.\.\.

3. 利用Markdown编写简单的个人博客，并利用github pages部署

4. 学习go的数组、切片，并完成以下任务：

    - 给定s := make\(\[\]byte, 5\)，那么len\(s\) 和 cap\(s\) 分别是多少？令s = s\[2:4\]，len\(s\) 和 cap\(s\) 又分别是多少？

    - 比较**字符串**"hello，世界"的**长度**和for range该字符串的循环**次数**

5. 将学习的笔记/代码上传到GitHub，建议新建一个学习仓库，把每周的任务分文件夹上传



# Week2\(11\.9\-11\.15\)Go语言深入

> 本周涉及的知识量较大，学习过程中应有一定取舍，请重点关注主线任务相关的内容。
> 
> 另外，作为后端入门学习路线，我们不希望在语言本身停留过久。此后的学习路线里，若非必需，将鲜有Go语言语法层面的任务要求，请同学们务必在本周内认真打下基础。
> 
> 当然，我们也乐于看到往后的你仍能保持对语言本身的学习热情。
> 
> 

## 学习内容

### 复杂结构与并发

1. [《The way to Go》](https://www.kancloud.cn/kancloud/the-way-to-go/72432)第6、8、10、13、14章

2. [《go圣经》](https://www.kancloud.cn/hartnett/gopl-zh/126045)第四、五、八、九章

**重点关注：**

1. 闭包和defer语句

2. 理解什么是并发，并行/串行，如何使用并发，尽可能发散地了解相关内容（**goroutine，channel、sync等**）

### go模块管理

- 学习gowork,goroot,gopath,gomod的概念和用法（知道一个标准的go项目长什么样，以及如何管理即可）

- Go官方博客：[Using Go Modules \- The Go Programming Language](https://go.dev/blog/using-go-modules)

- 菜鸟教程：[Go Modules \| 菜鸟教程](https://www.runoob.com/go/go-modules.html)

### 拓展学习

1. 《图解HTTP》第1\-2章，了解一点网络相关知识

[《图解HTTP》完整彩色版\.pdf](图片和附件/《图解HTTP》完整彩色版.pdf)

2. 学习go语言编程规范：[Uber\-go语言编程规范](https://github.com/xxjwxc/uber_go_guide_cn)

## 主线任务

1. 理解map和slice内存扩容的区别

2. 利用闭包实现一个计数器

3. 基于下面这个结构体实现四个方法：

- Average：返回平均分；`Scores` 为空时返回 `0`。

- AddScore：追加一个成绩，**调用方能看见这个改动**。

- Top：返回最高的 `n` 个成绩，从高到低。`n` 超过长度时返回全部，`n <= 0` 时返回 `nil`。**不能修改 ****`s.Scores`**** 本来的顺序，也不能让返回的切片存在影响原数据的可能。**

- Merge：合并两个人的成绩，返回一个新的 `Student`（`Name` 用接收者的）。**合并结果和两个原对象必须互不影响。**

```Go
type Student struct {
    Name   string
    Scores []int // 记录若干项成绩
}
```

4. 思考以下程序在并发出现panic的原因，并解决

```Go
package main

type message struct {
    Topic     string
    Partition int32
    Offset    int64
}

type FeedEventDM struct {
    Type    string
    UserID  int
    Title   string
    Content string
}

type MSG struct {
    ms        message
    feedEvent FeedEventDM
}

const *ConsumeNum *= 5

func main() {
    var consumeMSG []MSG
    var lastConsumeTime time.Time // 记录上次消费的时间
    msgs := make(chan MSG)

    //这里源源不断的生产信息
    go func() {
       for i := 0; ; i++ {
          msgs <- MSG{
             ms: message{
                Topic:     "消费主题",
                Partition: 0,
                Offset:    0,
             },
             feedEvent: FeedEventDM{
                Type:    "grade",
                UserID:  i,
                Title:   "成绩提醒",
                Content: "您的成绩是xxx",
             },
          }
          //每次发送信息会停止0.01秒以模拟真实的场景
          time.Sleep(100 * time.*Millisecond*)
       }
    }()

    //不断接受消息进行消费
    for msg := range msgs {
       // 添加新的值到events中
       consumeMSG = append(consumeMSG, msg)
       // 如果数量达到额定值就批量消费
       if len(consumeMSG) >= *ConsumeNum *{
          //进行异步消费
          go func() {
             m := consumeMSG[:*ConsumeNum*]
             fn(m)
          }()
          // 更新上次消费时间
          lastConsumeTime = time.Now()
          // 清除插入的数据
          consumeMSG = consumeMSG[*ConsumeNum*:]
       } else if !lastConsumeTime.IsZero() && time.Since(lastConsumeTime) > 5*time.*Minute *{
          // 如果距离上次消费已经超过5分钟且有未处理的消息
          if len(consumeMSG) > 0 {
             //进行异步消费 
             go func() {
                m := consumeMSG[:*ConsumeNum*]
                fn(m)
             }()
             // 更新上次消费时间
             lastConsumeTime = time.Now()
             // 清空插入的数据
             consumeMSG = consumeMSG[*ConsumeNum*:]
          }
       }
    }
}

func fn(m []MSG) {
    fmt.Printf("本次消费了%d条消息\n", len(m))
}
```

5. 使用for循环生成20个goroutine,每个goroutine随机休眠0\~1000ms，并向一个channel传入随机数和goroutine编号\(从1\-20\)，等待这些goroutine都生成完后，想办法给这些随机数**按照编号进行排序**\(输出排序前和排序后的结果,要求不使用额外的空间存储这20个数据\)

6. 拓展题：只使用channel进行并发控制，交叉打印下面两个字符串（要求一个打印完，另一个会继续打印）
"ABCDEFGHIJKLMNOPQRSTUVWXYZ" "0123\.\.\."
得到："AB01CD23EF34\.\.\."（不会的话可以降低难度，使用其他的并发控制工具）

# Week3\(11\.16\-11\.22\) Web基础与简单并发实践

> 本周内容和招新阶段的学习内容有所重合，可以算作是复习拓展（你们招新时有好好学对吧👁️👁️👁️👁️）
> 
> 主要是一些计算机网络基础概念，有大致理解即可，无需死记硬背
> 
> 我们更希望你将重心放到实践部分（构造请求、以及主线任务的完成）
> 
> 

### http基础：

1. 了解web请求的基本流程（客户端，服务端）

2. 了解TCP/IP协议，http协议

3. 相关概念：url，ip，请求头,响应头，负载，状态码等

推荐阅读：

> 当然你也可以观看招新直播
> 
> 

《图解http》（链接见Week2拓展阅读）

### JSON in Go

> ~~JSON是谁？~~
> 
> 

|基本概念|[菜鸟教程\(json\)](https://www.runoob.com/json/json-tutorial.html)|
|---|---|
|JSON in Go|[JSON \- Go圣经](https://golang-china.github.io/gopl-zh/ch4/ch4-05.html) [JSON数据格式](https://www.kancloud.cn/kancloud/the-way-to-go/81393)|

### go如何构建http请求

> 这一部分招新直播也有讲解
> 
> 

深入学习：[Go语言标准库](https://studygolang.com/pkgdoc)

### 鉴权

> **务 必 捋 清 概 念**
> 
> 按照往年的经验，以后的前后端对接任务里，登录鉴权会是一个不小的问题
> 
> 

|参考资料|[还分不清 Cookie、Session、Token、JWT？看这一篇就够了](https://developer.aliyun.com/article/1358589)|
|---|---|

## 主线任务：

1\.完成小游戏[木犀骇客](https://github.com/weiji6/http-theft-bank-start-template)（如果中途遇到游戏本身出错，请及时在群内反馈）

Tips:

1. 原来的仓库的工具包中有个网站已失效，导致使用工具包无法完成，目前已解决，请使用现在的木犀骇客仓库

2. 每一步都要带passport的头

3. 最后一个检查点，只要上传一个可运行成功的带main函数的go文件即可

2\.利用上周学习的并发基础内容（goroutine、channel、sync包），完成[**招新机试第四题**](https://vcnay0rphntt.feishu.cn/wiki/NczywznCEifJiqk65LIcIDexnif#share-Hh5AdDtKtowlk3xFFlgco44vn25)

# Week4\(11\.23\-11\.29\)web服务

> 本周将学习服务端的编写，也可以是看作正式入门后端的第一步
> 
> 如果你在前期的理论学习中投入了足够多的时间，对服务端有基本的了解，本周将不会有太多知识层面的难度
> 
> 

## 学习内容

### 如何搭建一个服务

1. 推荐阅读: [Go Web 基础](https://learnku.com/docs/build-web-application-with-golang/3-web-basis/3167)

2. 理解一个简单的web服务: [Web服务 \- Go圣经](https://golang-china.github.io/gopl-zh/ch1/ch1-07.html)

### 拓展学习

#### Apifox

学习[如何编写swagger](https://blog.csdn.net/baidu_33256174/article/details/136404232)，使用[go\-swagger](https://github.com/go-swagger/go-swagger)自动生成文档，导入apifox测试

#### gin框架

[gin框架](https://gin-gonic.com/zh-cn/docs/)是非常流行、轻量且高性能的 Web 开发框架，在学习完原生server后可以尝试使用gin框架完成

## 主线任务：

利用学习内容完成用户管理系统：

1. 具有注册、登录、修改密码、获取和修改用户信息等功能

2. 登陆功能需要存储用户状态，用 cookie/session/token 之一实现即可

3. 定义一个结构体存储用户，用户具有用户名、昵称等基本信息

4. 不需要数据持久化，使用全局变量存储即可，也可以试试存文件里

5. 只需要写后端API，不需要写前端页面

6. [Apifox](https://apifox.com/)测试

# Week5\(11\.30\-12\.6\) 数据库

> 鉴于第一次接触数据库相关内容，我们想让你尽可能多地了解一些概念以及规范性问题
> 
> 

## 学习内容

### MYSQL

**学习目标:**

1. 了解数据库的基本概念，了解关系型数据库和非关系型数据库的区别

2. 安装 MySQL \(物理机或[docker](https://vcnay0rphntt.feishu.cn/wiki/Oi8Nw149siEyPMkk9GRcdk02nOz?fromScene=spaceOverview#share-JbPodgGmLo6ys6xxDKvcfuFenJZ)安装，推荐后者\)

3. 学习数据库三范式\+BCNF范式

4. 学习 SQL 基本语法和mysql基本使用（终端和可视化都要会）

    - SQL 支持的数据类型（以 MySQL 版为主）

    - 数据定义语言 DDL：

        - 数据库的创建、删除； 

        - 对表的创建、删除和修改；

    - 数据操纵语言 DML：

        - 表数据的增删改

        - 数据的查询（排序、过滤、数量限制等）

        - 表连接

**参考资料:**

|mysql安装|[mysql安装教程](https://www.runoob.com/mysql/mysql-install.html)|
|---|---|
|可视化工具|[dbeaver](https://dbeaver.io/)|
|sql基础语法|[菜鸟教程sql](https://www.runoob.com/sql/sql-tutorial.html)，[菜鸟教程mysql](https://www.runoob.com/mysql/mysql-tutorial.html)，其实随便看点啥都行蛮简单的|
|database/sql库|[database/sql](https://pkg.go.dev/database/sql) |

# Week6\(12\.7\-12\.13\)服务器与容器

## 学习内容

### 本地Linux环境

|入门介绍|[linux入门介绍\(通俗易懂，快速理解linux\)\_linux和ubuntu有什么关系\-CSDN博客](https://blog.csdn.net/weixin_45533131/article/details/142434993)|
|---|---|
|安装|Windows系统必做、Mac系统忽略<br>1. [安装 WSL](https://learn.microsoft.com/zh-cn/windows/wsl/install) OR [win11如何安装wsl](https://blog.csdn.net/weixin_44589672/article/details/130806222)<br>2. [解决"wsl: 检测到 ](https://www.cnblogs.com/hg479/p/17869109.html)[localhost](https://www.cnblogs.com/hg479/p/17869109.html)[ 代理配置，但未镜像到 WSL。NAT 模式下的 WSL 不支持 ](https://www.cnblogs.com/hg479/p/17869109.html)[localhost](https://www.cnblogs.com/hg479/p/17869109.html)[ 代理"](https://www.cnblogs.com/hg479/p/17869109.html)|
|基础命令|[Linux常用指令](https://blog.csdn.net/ttrr27/article/details/135424226)|
|vim|https://juejin\.cn/post/6844903983727771661|

### 申请服务器

申请一台自己的服务器，任何云厂商都行，参看下面这篇白嫖阿里云的

[如何白嫖一个阿里云服务器](https://vcnay0rphntt.feishu.cn/wiki/KgICwPMtMibb2ukxaEjcqhk4n8f)

### Docker学习

> docker是一个容器化平台，简单的来说就是可以把一堆乱七八糟的软件与你的电脑环境隔离开来，你在本地能够运行，在服务器上也能运行。run docker everywhere！
> 
> 

1. Docker安装（由于国内镜像大多无法使用可以去这里找镜像源：https://github\.com/dongyubin/DockerHub）

    我一直用的比较稳定的镜像源：https://docker\.m\.daocloud\.io

    |    本地安装|    [Docker: Accelerated Container Application Development](https://www.docker.com/)|
    |---|---|
    |    服务器安装|    [docker菜鸟教程](https://www.runoob.com/docker/ubuntu-docker-install.html)|

2. Docker学习（dokcer基本命令以及docker\-compose的简单使用）

    |    快速入门|    [阮一峰docker超快速入门](https://ruanyifeng.com/blog/2018/02/docker-tutorial.html)|
    |---|---|
    |    深度学习|    [docker菜鸟教程](https://www.runoob.com/docker/docker-tutorial.html)，[docker从入门到实践](https://docker-practice.github.io/zh-cn/)|

## 主线任务：

1. 在本地配置Linux环境

2. 完成[小游戏](https://deep-inside-the-container.muxixyz.com/start) \(在docker logs处卡关的同学可以重新拉一下镜像,已经更新了\)

# Week7\(12\.14\-12\.20\)MVC与gorm

## 学习内容

### MVC架构

学习MVC架构的职责划分，划分的原则

### gorm

学习如何使用gorm来操作数据库

### ER图与UML图

1. 了解什么是ER图和UML图

2. 会画ER图和常用的UML图\(类图,时序图,数据流图之类的\)

3. 理解UML图与mysql表的对应关系

|UML图|[概念](https://www.visual-paradigm.com/cn/guide/)，[示例图](https://circle.visual-paradigm.com/diagram-examples/)|
|---|---|
|ER图|[ER图教程](https://zq99299.github.io/mysql-tutorial/ali-new-retail/03/02.html)|
|画图工具|[whimsical](https://whimsical.com/,) ，[boardmix](https://boardmix.cn/)|

## 主线任务

使用ER图和UML类图完成学校图书馆系统的设计

使用gin和gorm，MVC架构完成一个图书管理系统的后端服务，包括但不限于：

1. 登陆注册

2. 管理员与普通用户权限的差异

3. 图书的增删改查，图书信息包括书名，作者，库存\(管理员\)

4. 借书/还书\(管理员和普通用户均可\)

