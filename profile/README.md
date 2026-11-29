<!-- suppress HtmlDeprecatedAttribute -->

<div align="center">

  <img src="https://raw.githubusercontent.com/xjtu-dzhz/dzhz/main/web/src/wasmJsMain/resources/icons/icon-512.png" width="112" alt="岱宗盒子" />

  <h1>岱宗盒子</h1>

  <p><strong>西安交通大学开源校园应用平台</strong></p>

  <p>
    面向西安交通大学学生的校园工具箱，聚合课表、成绩、考勤、图书馆、校园卡、思源学堂等校内服务。
    <br />
    基于 Kotlin Multiplatform 开发，提供 Android、Windows 与 Linux 客户端，并支持自行运行 Web/WASM 版本。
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
    <a href="https://dzhz.zyxf.top/xjtu-toolbox/apk/latest/app-release.apk"><strong>下载安卓版（国内直链）</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/xjtu-dzhz/dzhz/releases/latest">GitHub Releases</a>
    &nbsp;·&nbsp;
    <a href="https://dzhz.top">官网 dzhz.top</a>
  </p>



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
| **原生实现** | 客户端基于 Kotlin Multiplatform 构建，不依赖网页封装。 |
| **数据直连** | 校园服务请求由用户设备直接访问学校系统，不经项目自建业务中转服务器。 |
| **代码开源** | 主项目以 GPL-3.0 协议发布，源代码公开。 |
| **开放扩展** | 提供插件接口，校内组织与个人均可接入、独立发布和维护自有服务。 |

## ✨ 主要功能

| 模块 | 核心能力 |
|:---|:---|
| 📅 **日程与学业** | 多学期课表、调停补课、考试安排、桌面小组件；成绩与 GPA、考勤流水、请假销假、评教截止提醒。 |
| 💳 **校园生活** | 校园卡与付款码、加餐券、场馆预订、活动报名签到；三校区图书馆座位查询、预约与签到。 |
| 📚 **学习资源** | 思源学堂作业、课件与直播回放；空闲教室、全校课程检索、仲英学辅资料，以及教务与学院通知聚合。 |
| 🤖 **小岱与社区** | 内置校园 AI 助手「小岱」，可用自然语言查询校园信息；基于 GitHub Discussions 的原生论坛，可直接在 App 内发帖讨论。 |

Android 为主，另有 Windows / Linux 桌面端；界面基于 MIUIX，适配平板、折叠屏与深色模式。Web/WASM 版本目前没有公共部署，需要自行运行。

## 🧩 插件生态

校内组织与个人可以将自有服务开发为插件，独立发布、独立维护，用户按需安装。可用插件可在 Android 客户端的「插件 → 在线市场」中查看。

<table width="100%">
  <tr>
    <td width="40%" valign="top">
      <h3>🌟 精选插件</h3>
      <ul>
        <li>🧩 <a href="https://github.com/xjtu-dzhz/dzhz-plugin-pkxdt">彭康资料库</a></li>
        <li>🧮 <a href="https://github.com/xjtu-dzhz/dzhz-plugin-calculator">计算器</a></li>
      </ul>
    </td>
    <td width="60%" valign="top">
      <h3>🛠️ 给开发者</h3>
      <p>从模板开始构建自己的插件。原生插件可使用宿主组件构建界面，也可为小岱提供本地工具；网页插件适合已有 Web 服务的快速接入。</p>


<a href="https://github.com/xjtu-dzhz/dzhz-plugin-template">
        <picture>
          <source
            media="(prefers-color-scheme: dark)"
            srcset="https://github-stats-extended.vercel.app/api/pin?username=xjtu-dzhz&amp;repo=dzhz-plugin-template&amp;card_width=540&amp;description_lines_count=1&amp;theme=dark_github_repocard"
          />
          <img
            src="https://github-stats-extended.vercel.app/api/pin?username=xjtu-dzhz&amp;repo=dzhz-plugin-template&amp;card_width=540&amp;description_lines_count=1&amp;theme=light_github_repocard"
            alt="原生插件开发模板"
            width="540"
          />
        </picture>
      </a>
      <br />
      <a href="https://github.com/xjtu-dzhz/dzhz-plugin-web-template">
        <picture>
          <source
            media="(prefers-color-scheme: dark)"
            srcset="https://github-stats-extended.vercel.app/api/pin?username=xjtu-dzhz&amp;repo=dzhz-plugin-web-template&amp;card_width=540&amp;description_lines_count=1&amp;theme=dark_github_repocard"
          />
          <img
            src="https://github-stats-extended.vercel.app/api/pin?username=xjtu-dzhz&amp;repo=dzhz-plugin-web-template&amp;card_width=540&amp;description_lines_count=1&amp;theme=light_github_repocard"
            alt="网页插件开发模板"
            width="540"
          />
        </picture>
      </a>
      <p align="right">📖 <a href="https://github.com/xjtu-dzhz/dzhz/blob/dev/docs/plugins.md">插件开发文档</a></p>
    </td>
  </tr>
</table>

## 💬 社区状态

<div align="center">
  <a href="https://github.com/xjtu-dzhz/dzhz/discussions">
    <picture>
      <!-- generated/discussion.svg 使用 prefers-color-scheme 内部样式，以单个文件适配明暗主题。 -->
      <source
        media="(prefers-color-scheme: dark)"
        srcset="https://raw.githubusercontent.com/xjtu-dzhz/.github/main/generated/discussion.svg"
      />
      <img
        src="https://raw.githubusercontent.com/xjtu-dzhz/.github/main/generated/discussion.svg"
        alt="岱宗盒子组织 Discussion 社区状态统计"
        width="100%"
      />
    </picture>
  </a>
</div>

<sub>此处预留社区状态统计卡片；接入定时生成工作流后，将每日更新组织内岱宗盒子相关项目的 Discussions 状态。</sub>

## 🤝 参与贡献

- 💬 问题反馈与交流：前往 [Discussions](https://github.com/xjtu-dzhz/dzhz/discussions) 或使用 App 内「社区」功能。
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
