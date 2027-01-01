<!-- suppress HtmlDeprecatedAttribute -->

<div align="center">

  <img src="https://raw.githubusercontent.com/xjtu-dzhz/dzhz/main/web/src/wasmJsMain/resources/icons/icon-512.png" width="112" alt="岱宗盒子" />

  <h1>岱宗盒子</h1>

  <p><strong>面向西安交通大学学生的开源校园工具</strong></p>

  <p>
    从课表、考试和思源学堂，到自习找座、查校园卡和搭校车，把常用校园服务放在一起。
    <br />
    提供 Android、Windows 和 Linux 客户端，Web/Wasm 版可自行部署。macOS 和 iOS 即将上线。
  </p>

  <p>
    <a href="https://github.com/xjtu-dzhz/dzhz/releases/latest">
      <img src="https://img.shields.io/github/v/release/xjtu-dzhz/dzhz?label=%E6%9C%80%E6%96%B0%E7%89%88&amp;color=d4453b&amp;style=flat-square" alt="最新版" />
    </a>
    <a href="https://github.com/xjtu-dzhz/dzhz/stargazers">
      <img src="https://img.shields.io/github/stars/xjtu-dzhz/dzhz?label=Stars&amp;color=f2b632&amp;style=flat-square" alt="Stars" />
    </a>
    <a href="https://github.com/xjtu-dzhz/dzhz/actions/workflows/build.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/xjtu-dzhz/dzhz/build.yml?label=build&amp;logo=github&amp;style=flat-square" alt="Build &amp; Release" />
    </a>
    <img src="https://img.shields.io/badge/Android-12%2B-3ddc84?logo=android&amp;logoColor=white&amp;style=flat-square" alt="Android 12+" />
    <img src="https://img.shields.io/badge/Kotlin-Multiplatform-7f52ff?logo=kotlin&amp;logoColor=white&amp;style=flat-square" alt="Kotlin Multiplatform" />
    <a href="https://github.com/xjtu-dzhz/dzhz/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/xjtu-dzhz/dzhz?label=License&amp;color=4a6fa5&amp;style=flat-square" alt="License" />
    </a>
  </p>

  <p>
    <a href="https://dl.dzhz.top/apk/latest/app-release.apk"><strong>下载安卓版（Android 12+）</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/xjtu-dzhz/dzhz/releases/latest">桌面端下载（Windows / Linux）</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/xjtu-dzhz/dzhz/blob/dev/docs/api-contract.md#运行">Web/Wasm 自建指南</a>
    &nbsp;·&nbsp;
    <a href="https://dzhz.top">官网 dzhz.top</a>
    &nbsp;·&nbsp;
    <a href="https://dzhz.top/features">各端功能对照</a>
  </p>

  <p><a href="https://ifdian.net/a/dzhz-ui">在爱发电支持项目</a></p>

</div>

> 泰山不让土壤，故能成其大。&nbsp;&nbsp;&nbsp;&nbsp;——李斯《谏逐客书》

<div align="center">
  <a href="https://github.com/xjtu-dzhz/dzhz">
    <picture>
      <source
        media="(prefers-color-scheme: dark)"
        srcset="https://github-stats-extended.vercel.app/api/pin?username=xjtu-dzhz&amp;repo=dzhz&amp;description_lines_count=1&amp;card_width=600&amp;theme=dark_github_repocard"
      />
      <img
        src="https://github-stats-extended.vercel.app/api/pin?username=xjtu-dzhz&amp;repo=dzhz&amp;description_lines_count=1&amp;card_width=600&amp;theme=light_github_repocard"
        alt="岱宗盒子主仓库卡片"
        width="600"
      />
    </picture>
  </a>
</div>

## 🌱 项目原则

| 原则 | 说明 |
|:---|:---|
| **跨端开发** | 基于 Kotlin Multiplatform 共享校园服务与业务逻辑，客户端适配手机、平板和桌面。 |
| **校园服务直连** | Android 和桌面端由设备发起校园服务请求，并按需使用学校 WebVPN。Web/Wasm 版由自建的 `serve` 实例访问学校系统。 |
| **代码开源** | 主项目以 GPL-3.0 协议发布，源代码公开。 |
| **开放扩展** | 提供插件接口，校内组织与个人均可接入、独立发布和维护自有服务。 |

## ✨ 主要功能

| 模块 | 核心能力 |
|:---|:---|
| 📅 **课表与日程** | 查看多学期课表、调停补课和考试安排，管理个人日程。Android 可将课表同步到系统日历，也可添加主屏幕小组件。 |
| 🎓 **教务与学业** | 查询成绩、GPA、考勤与 iClass 签到，查看评教任务。本科生可查培养方案、学分和毕业要求，打开电子成绩单及在读证明入口。 |
| 📚 **自习与学习资料** | 按校区和时段查空闲教室，查询三校区图书馆空位并预约、换座或签到。浏览全校课程、教师信息、课程教材、电子书及仲英学辅资料。 |
| 🖥️ **思源学堂** | 查课程作业、课件、评分和课程公告，观看直播回放，并在下载管理中查看课件与回放任务。 |
| 💳 **校园生活** | 查校园卡余额和消费明细，打开付款码、查看加餐券；查校车班次、预订体育场馆、查体测成绩、浏览第二课堂活动与校园通知。 |
| 💬 **社区与学期回顾** | 浏览 GitHub Discussions，登录后可发帖和互动。参加应用内投票或提交反馈，也能在学期手账里回顾课表、成绩和消费。 |
| 🛠️ **个性化与存档** | 调整首页卡片、主题与宽屏布局，管理多个校园账号，在支持的平台间导入导出存档。 |

查看使用入口、平台差异和账号要求，见[官网功能对照](https://dzhz.top/features)。

### 🤖 小岱

配置模型服务和 API Key 后，可以用对话查课表、成绩、空教室和校园卡，也可以搜索公开信息、阅读网页或管理对话与记忆。Android 端可通过对话设置闹钟。查询个人校园信息时，相关数据会随请求发送至所配置的模型服务。

## 🧩 插件生态

校内组织与个人可以开发、独立发布并维护自己的插件。上架插件可在[网页版插件市场](https://dzhz.top/plugins)浏览，也可在 Android 客户端的「插件 → 在线市场」安装。

| 插件 | 用途 |
|:---|:---|
| 计算器 | 标准和科学计算，历史记录保存在本机。 |
| 小组约时间 | 标记空闲时段，汇总成员应答，找出共同有空的时间。 |
| 教材助手 | 支持触控笔批注、教材页笔记和平板分屏问小岱。 |
| 番茄钟 | 自定义专注与休息时长，支持后台提醒和专注勿扰。 |
| 校园网络遥控器 | 查看校园网在线信息，发送登录和注销指令。 |

开发插件可从 [Android DEX 插件模板](https://github.com/xjtu-dzhz/dzhz-plugin-template)或[网页插件模板](https://github.com/xjtu-dzhz/dzhz-plugin-web-template)开始。DEX 插件通过宿主提供的界面节点描述页面，也可向小岱注册工具。JavaScript 和声明式扩展的适用范围见[插件开发文档](https://github.com/xjtu-dzhz/dzhz/blob/dev/docs/plugins.md)。

## 🎨 开源组件

[compose-dzhz-ui](https://github.com/xjtu-dzhz/compose-dzhz-ui) 是岱宗盒子开发分支使用的 Compose Multiplatform 界面组件库。项目提供独立的[在线演示](https://xjtu-dzhz.github.io/compose-dzhz-ui/)和[接入文档](https://xjtu-dzhz.github.io/compose-dzhz-ui/guide/getting-started)。组件库还处于 Alpha 阶段，当前可通过源码接入。

| 组件示例 | 可以用来做什么 |
|:---|:---|
| [卡片板](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/board) | 搭建可分组、拖动和调整卡片大小的首页或仪表盘。 |
| [周表](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/week-grid) | 按星期和实际起止时间排列课程、会议和日程。 |
| [玻璃底栏](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/glass-bottom-bar) | 点击或按住滑动，在几个主页面之间切换。 |
| [底部面板](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/round-sheet) | 从底部展开选项、详情或表单。 |
| [交互走势图](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/touch-chart) | 按住或横滑查看消费、成绩等数据在各时间点的数值。 |
| [座位格](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/seat-cell) | 在选座界面区分空位、占用、我的座位和收藏。 |
| [点赞按钮](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/like-button) | 展示点赞状态，切换时同步更新图标和计数。 |
| [Markdown 正文](https://xjtu-dzhz.github.io/compose-dzhz-ui/components/markdown) | 渲染笔记、帮助文档和对话正文，支持公式、表格和任务列表。 |

组织也维护 [kmp-pinyin](https://github.com/xjtu-dzhz/kmp-pinyin)（按全拼、首字母或拼音汉字混输搜索中文）和 [material-color-utilities-ohos](https://github.com/xjtu-dzhz/material-color-utilities-ohos)（鸿蒙端的动态配色与图片取色适配）。

## 💬 社区

从 App 内的「社区」或 [GitHub Discussions](https://github.com/xjtu-dzhz/dzhz/discussions) 查看公告、提建议或参与讨论。也可通过 App 的反馈中心提交问题、查看回复。

## 🤝 参与贡献

- 🐛 Bug 反馈：请在 [Issues](https://github.com/xjtu-dzhz/dzhz/issues) 中说明应用版本、设备系统、涉及模块与复现步骤；请勿粘贴账号、密码、Cookie 或 API Key。
- 🧑‍💻 代码贡献：欢迎提交 Pull Request，参与开发前请阅读 [贡献指南](https://github.com/xjtu-dzhz/dzhz/blob/main/CONTRIBUTING.md)。
- 🌱 加入维护：欢迎通过[加入我们](https://github.com/xjtu-dzhz/dzhz/discussions/new?category=join-us)了解参与方式。

## 👥 贡献者

<div align="center">
  <a href="https://github.com/xjtu-dzhz/dzhz/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=xjtu-dzhz/dzhz" alt="岱宗盒子贡献者" />
  </a>
</div>

---

<div align="center">
  <sub>
    本项目为学生自发的开源项目，非西安交通大学官方产品，与学校无隶属关系。<br />
    图标形象为「交小西」，版权归<a href="https://space.bilibili.com/3494379805215567">交小西制作组</a>所有，经授权使用。
  </sub>
</div>
