
# 《刨根问底 Triton》- 图解一个真实 AI 编译器的五脏六腑

<a href="https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA"> 
  <img src="https://img.shields.io/badge/磨刀砍柴Debug-purple?style=for-the-badge" alt="磨刀砍柴Debug"> 
  <img src="https://img.shields.io/badge/出品-green?style=for-the-badge" alt="出品">
</a>

- **😫 问题1：为什么 会有 这个系列？** 
  
  作为一个程序猿，很想瞅瞅一个 “活生生” 的编译器的运转细节。

- **😫 问题2：为什么 要写 这个系列？** 
  
  因为 AI 芯片越多，编译器这玩意儿就越值钱，写它有前途。

---

**🔪 拿谁下手？我选的是：OpenAI 开源的 Triton**——一个AI编译器，够新、够热、源码够典型，正好拿来开刀。

这个系列不讲虚的，**每周会选一个小点切入**——可能是一行代码、一条命令，也可能是一个文件。从这些最具体的细节下手，一步步摸进 Triton 的源码深处，把编译器的老底扒个底掉儿。🔍

下面就是**每周要干的事**：👇

![Alt text](./pic/framework.png)

行了，废话不多说，刨根问底，走起...

---

## [开篇词：不啃龙书，10 周如何把 Triton 编译器扒了个底掉儿？](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)



## 📜 第一卷：Triton 价值破局 —— 为什么学？

> **📖 这卷讲啥：**
> 
> 先把你忽悠瘸——不对，忽悠信——**AI时代，编译器这东西真值得学**。
> 
> 用趋势“吓唬”你，用痛点“扎”你心，再用案例“勾引”你。总之让觉得**浪费几周时间，👀瞅瞅一个活生生的编译器的“五脏六腑”，这买卖不亏**。
> 
> 代码基本不细讲（毕竟，用不到的东西，提前说了都是浪费你我的时间），纯纯心智按摩。

### [🗓️ 第一周：【价值破局】2026 玩透 OpenAI 的 Triton，等于 2014 年 All in 移动互联网](https://mp.weixin.qq.com/s/A3P8kqzX2nd4XQvAVpML5g)

> **🌬️ 时代风口：** 
> 
> 你可能好奇：一个好好的程序员，不研究编程语言，却研究上编译器了，是不是有点不务正业？编译器到底有啥用？这周不写代码，专治"**编译器跟我有啥关系**"这个病。


📚 《刨根问底 Triton 编译器》第 01 周，连载目录：

| 📝 主线 | 🥚 番外 |内容（点击直达） |
| :--- | :--- |:--- |
| 📝 **Day 01** |  |[一个想挣钱的程序猿：为啥放着算法不卷，盯上编译器了？](https://mp.weixin.qq.com/s/Lq-6EEiPIa8CRFgmRYPA2Q) |
| 📝 **Day 02** |  |[编译器"选美"：GCC / Clang / Triton，到底翻谁的牌子？](https://mp.weixin.qq.com/s/fuH4b16aFf-B5ZqdDK60GA) |
| 📝 **Day 03（上）** |  |[人人都说 Triton 牛，凭啥？（上 · 三张面孔，认识它）](https://mp.weixin.qq.com/s/7EtRA9PpDzWGZ6OtmmNjOg) |
| 📝 **Day 03（下）** |  |[人人都说 Triton 牛，凭啥？（下 · 三个创新，贼值钱）](https://mp.weixin.qq.com/s/DD7S5pYSOhCRW-k2ZQhCDw) |
| 📝 **Day 04** |  |[4天前：编译器跟我有毛关系？4天后：不学Triton感觉亏了一个亿](https://mp.weixin.qq.com/s/K0bKZFHXi-8U-R8aoPeuew) |
|  | **Triton 的底气** |["选美冠军" Triton 的底气：幕后两位"大佬"终于藏不住了](https://mp.weixin.qq.com/s/zx2qKBc6OXCCqq06TvGdug) |
|  | **Triton 的朋友圈** |[两位"大佬"只是开胃菜——Triton 的朋友圈里全是硬核玩家](https://mp.weixin.qq.com/s/XmaZUlJuIYQryo596sNq6w) |
|  | 🧭 **八卦** |[心路历程：2周9篇20粉，写Triton的我，被眉笔一哥“骂”到不敢弃更](https://mp.weixin.qq.com/s/hVIJ-0mkokCOwwcFFQfnOw) |


🎯 8 篇文章怎么排？一张图带你速览全貌，一图胜千言：

![Alt text1](./pic/flow1.png)

---

## [📜 第二卷：Triton 变形记 —— 编译器怎么干活？](https://mp.weixin.qq.com/s/OnkqIxnJUqUZDnnHZWrdCg)

> **📖 这卷干啥：** 
> 
> 不整虚的，直接从宏观到微观，**把 Triton 编译器从 Python 到 GPU 的"变形"全过程捋一遍**。不保证你全会，保证你看了不困。
>
> **🚩 立个Flag：** 
> 
> 将一段代码作为整体切入点，花四周时间，不干啥，就带你瞅瞅，一个活生生的编译器，到底是怎么一步步把编译、执行整条线干完的。
>
> **🗺️ 本卷主线：**
> 
> 宏观全景（第2周：代码蜕变全流程认知）→ compile源码（第3周：JITFunction.run → _do_compile → compile）→ run二进制（第4周：cubin→GPU launch）→ 全栈串联（第5周：💾~/.triton→文件视角下的编译器）

---

### [🗓️ 第二周：【代码蜕变】一段 Python 代码的"西游记"：你敲下代码，Triton 忙活了个啥？](https://mp.weixin.qq.com/s/9Jt0X4T9uQWysdINUkK1Lw)

> **🔍 磨刀砍柴：** 先不急着钻细节，而是👀**瞅瞅一段 Triton 代码从写到跑的全过程**。先让你知道 Triton 这个编译器，导演的整部戏在演啥，后面几周再一帧一帧研究，即第三周瞅瞅 Triton 的编译机制，第四周瞅瞅 Triton 的执行机制。
>
> **👋 混个脸熟：** 选个最简单的"小白鼠"代码，从它出生（import）到跑完（GPU执行），每一步都👀盯死了看一看，先对 Triton 混个脸熟。
>
> **📋 每日预览：** 刨根问底一段代码（选小白鼠）→ 你以为 import 只是导包？（Triton 开机）→ @jit 装饰器让函数飞（狸猫换太子）→ 2 行代码搞定 GPU（启动流程）→ 图解蜕变全流程（全景回顾）→ 官网教程升华

📚 《刨根问底 Triton 编译器》第 02 周，连载目录：

| 📝 主线 | 🥚 番外 | 内容（点击直达）|
| :--- | :--- |:--- |
| 📝 **Day 01** | |[Triton 网上代码那么多，为啥我偏偏挑了这 20 行来“开刀”？](https://mp.weixin.qq.com/s/i7AhGyq44_3wlLoeMjyaUg) |
| 📝 **Day 02** | |[别以为 import 只是导包，它的“前戏”多着呢！](https://mp.weixin.qq.com/s/Q9esQK46-C-LWaIk1AMQQg) |
|  | 🥚 **Triton 认识硬件？** |[刚装完 Triton，它咋知道你的硬件是 N 卡还是 A 卡？](https://mp.weixin.qq.com/s/hhAzSfjcsDkNgHfJnKjffA) |
|  | 🥚 **Triton 真身露馅** |[震惊！你写的 Triton，真身居然藏在 C++ 里？](https://mp.weixin.qq.com/s/Saun1f8atDgAoCYH20iX4g) |
|  | 🥚 **Triton 玩“里应外合”** |[Triton 的面子是 Python，里子是 C++，这俩家伙是咋打配合的？](https://mp.weixin.qq.com/s/QPrYGfLMyME8aBSP7_7jdQ) |
|  | 🥚 **import 入手，值吗？**      |[一行 import triton，折腾 4 天？Triton 编译器，也配？](https://mp.weixin.qq.com/s/ELRN7igWLJBlmwN_shLrWg) |
| 📝 **Day 03** | |[加个 @triton.jit，凭啥 Python 就能原地起飞上 GPU？](https://mp.weixin.qq.com/s/fb9i-xSdopKa9yum0zsZVw) |
| 📝 **Day 04** | |[GPU 启动太麻烦，Triton 竟只用 2 行？真的假的](https://mp.weixin.qq.com/s/b1X2gwpJwZHQj_mhvyrpVQ) |
|  | 🥚 **GPU 启动猫腻** |[Triton：一个破 [grid]，凭啥“藏着” GPU 启动的猫腻？](https://mp.weixin.qq.com/s/AkZZGVIlChyhsD4qY3XIfQ) |
| 📝 **Day 05** | |[图解 Triton：扒光 Python 代码在 GPU 上“飞”的底裤](https://mp.weixin.qq.com/s/lPDPb-PoyJyFq36QFT2q-A) |
| 📝 **Day 06** | |[图解 Triton：学完 vector-add 别得瑟，剩下 10 个教程同骨架](https://mp.weixin.qq.com/s/0xiQY7ysz2FyLI0XXKSxeA) |


🎯 11 篇文章怎么排？一张图带你速览全貌，一图胜千言：

![Alt text2](./pic/flow2.png)

---


### 🗓️ 第三周：【编译链路】Triton 用一个 @jit 装饰器，就能让 Python 代码“变形”？

📚 《刨根问底 Triton 编译器》第 03 周，连载目录：

- [📝 Day 01：揭秘 Triton 编译机制：为什么 JITFunction 是理解它的核心地图？- 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 07：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)


🎯 xx 篇文章怎么排？一张图带你速览全貌，一图胜千言：等待更新...

---


### 🗓️ 第四周：【执行引擎】编译产物在硬盘里吃灰？Triton：等着，我送它去GPU上跑

📚 《刨根问底 Triton 编译器》第 04 周，连载目录：

- [📝 Day 01：凭啥@triton.jit编译完不能歇会？Triton执行机制帮你解惑 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

🎯 xx 篇文章怎么排？一张图带你速览全貌，一图胜千言：等待更新...

---

### 🗓️ 第五周：【全栈串联】刨完代码，刨文件——一个.cubin文件的“前世今生”，藏着Triton的“全流程真相”

📚 《刨根问底 Triton 编译器》第 05 周，连载目录：

- [📝 Day 01：你以为Triton只改了你的代码？扒一扒它在硬盘里的"小动作"——缓存、哈希、加载一手抓 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

🎯 xx 篇文章怎么排？一张图带你速览全貌，一图胜千言：等待更新...

---

### [📝 第二卷的总结篇 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

---

## 📜 第三卷：剖析Triton —— 源码长啥样？
---

### [📝 第三卷的引导篇]()

---

### 🗓️ 第六周：【源码剖析】刨根问底Triton仓库：看OpenAI如何"捏出"AI编译器的“五脏六腑”




- [📝 Day 01：20w行，26MB就捣鼓出一个AI编译器？看OpenAI如何"优雅"地写Triton - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

---

### 🗓️ 第七周：【构建Triton】从install到build一条龙服务，瞅瞅Triton是如何被“造”出来的




- [📝 Day 01：安装Triton那些事儿：装一个Triton，能学会多少花活？——从pip install看构建系统全貌 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)


---

### [📝 第三卷的总结篇 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

---

## 📜 第四卷：改造Triton —— 改哪里？怎么改？

---

### [📝 第四卷的引导篇 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

---


### 🗓️ 第八周：【后端扩展】源码读了，构建会了，该“干一票”了——给Triton加个CPU后端




- [📝 Day 01：剖析Triton后端实现（上）：先看官方标准答案——一套代码，怎么跑多硬件？ - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 07：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)


---


### 🗓️ 第九周：【代码生成】一段代码的“降维打击”：x+y要“换装四次”才能让GPU认识？Triton你累不累




- [📝 Day 01：学Triton代码生成，凭啥要先过MLIR这一关？——从官方的Toy编译器说起 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 06：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

---

### 🗓️ 第十周：【全栈贯通】代码读了，构建会了，后端加了——最后一步：给Triton加函数画句号




- [📝 Day 01：Triton加个函数那点事儿（上）：从一个error开始，徒手"生造"一个gather函数——方案→API→IR→Pass→空壳 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 02：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 03：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 04：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
- [📝 Day 05：磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)


### [📝 第四卷的总结篇 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)

---

## [刨根问底Triton——大结局：你已经是Triton的Contributor了 - 磨刀砍柴Debug，连载中...](https://mp.weixin.qq.com/s/1_xwYX0nVzXBsskGNw39mA)
