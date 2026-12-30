<p align="center">
  <picture>
    <source media="(max-width: 700px)" srcset="./panda-mobile.svg">
    <img width="100%" src="./panda-web.svg" alt="Yishao · 抱吐司的字符小熊猫 · AI 应用与创意编程｜Python、C++、TypeScript、JavaScript、React、Vue 3、FastAPI、SQLAlchemy、SQL、MySQL、SQLite、Agents、BM25、BGE、Three.js、GSAP、Godot、Figma、GitHub、GitLab。计划学习 Java。">
  </picture>
</p>

### [魔法办事处 · Magic Bureau](https://github.com/yishaoer011230/magic-bureau)

我把 AI 协作工作台做成了一座像素学院。点开自习室里的教员，就能看见它负责的任务和能读的项目资料。切回工程台，我可以逐行批注代码，对照浏览器实测截图，决定要不要把改动保存到本地分支。

<p align="center">
  <a href="https://github.com/yishaoer011230/magic-bureau/blob/main/academy.png"><img src="https://github.com/yishaoer011230/magic-bureau/raw/main/academy.png" width="49%" alt="夜读学院 · 在雨夜自习室查看 AI 角色和派发任务"></a>
  <a href="https://github.com/yishaoer011230/magic-bureau/blob/main/engineering.png"><img src="https://github.com/yishaoer011230/magic-bureau/raw/main/engineering.png" width="49%" alt="工程台 · 核对夜读馆预约页面的桌面和手机实测结果"></a>
</p>

[查看项目与验收示例](https://github.com/yishaoer011230/magic-bureau#readme)　·　开发中，截图来自 TeamDesk 开发版，使用合成数据。

<details>
<summary>检索实验 · 用口语提问，能找到原文吗？</summary>

我用 20 道自编口语题测试本地协作工具。加入 BGE 语义检索后，目标资料排在第一位的题数从 1 增至 14，但延迟也随之上升。我保留了开关，让使用者按需启用语义检索。

</details>

### 三维资产总览 · Three.js

🔒 **公司内部项目**　源码与业务数据保密。888 台服务器及经营指标均为模拟数据，档案馆仅展示空柜。

<!-- 私有项目。仅展示模拟数据与脱敏片段，不公开生产环境链接、设备资料或公司源码。 -->

<p align="center"><img src="./rack-light.webp" width="100%" alt="三维资产总览 · 环绕园区沙盘，进入机房拆解单机，服务器推入机柜，镜头从档案抽屉拉远，展现档案馆。模拟数据。"></p>

[查看园区总览大图](./overview-888.jpg)　 /　 [查看档案馆内景](./archive-hall.jpg)

我主导了三维资产总览的设计与开发，用 Three.js 还原园区、机房和机柜。管理层可以从全景逐层定位到单台服务器，销售可以打开设备档案核对租期。

镜头移动时，系统会降低渲染分辨率。我修复了镜头停下后画面仍然模糊的问题，让用户能看清设备细节。

<details>
<summary>查看定位流程示意图（模拟数据）</summary>

![独立绘制的机房示意图，名称、布局、编号和租期均为虚构](./overview.svg)

</details>

### 交互主页与像素动画

<p align="center">
  <a href="https://yishaoer011230.github.io/gacha-park/"><strong>仲夏夜 · 体验交互主页</strong></a>　 /　 <a href="https://github.com/yishaoer011230/gacha-park">查看源码</a>　 /　 <a href="./ddwo-60s-light.webp"><strong>哒哒坞 · 60 秒精华</strong></a>
</p>

<p align="center">
  <a href="https://yishaoer011230.github.io/gacha-park/"><img src="./gacha-light.webp" alt="仲夏夜 · 游乐园从白昼到入夜" width="50%"></a><a href="https://raw.githubusercontent.com/yishaoer011230/DDWo/main/%E5%93%92%E5%93%92%E5%9D%9E%E4%BB%8B%E7%BB%8D%E7%9F%AD%E7%89%87_V0.15.mp4"><img src="./ddwo-60s-light.webp" alt="哒哒坞 · 60 秒精华，三扇门、南瓜广场与深夜亮灯。点击下载原声全片。" width="50%"></a>
</p>

<p align="center"><a href="https://raw.githubusercontent.com/yishaoer011230/DDWo/main/%E5%93%92%E5%93%92%E5%9D%9E%E4%BB%8B%E7%BB%8D%E7%9F%AD%E7%89%87_V0.15.mp4"><strong>哒哒坞 · 下载原声全片</strong></a>　 02:14　 /　 1080p　 /　 MP4</p>

**仲夏夜**　我用 Three.js 和 GSAP 把个人主页做成了一台扭蛋机。转动星形摇柄，就能抽到一个项目。

**哒哒坞**　我把日常记忆放进掌机世界。一片落叶成了小屋的屋顶，一年后它还在那里。　[制作记录](https://github.com/yishaoer011230/DDWo)

<details>
<summary>产品设计、数据分析与交付经验</summary>

- **需求与原型**　访谈业务人员，撰写需求文档，用 Figma 设计产品展示页和客户询盘表单。
- **流程与权限**　将整单采购拆到单台设备签收，按机房、到货地点和负责人划分数据访问范围。
- **数据与评测**　用 Python 分析数据，对比关键词、BM25 与 BGE 语义检索的命中率和延迟。
- **开发与验收**　使用 AI 辅助开发，跟进 GitLab 合并请求，组织跨部门测试并编写操作手册。

</details>
