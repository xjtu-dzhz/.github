<div align="center">

<img src="https://raw.githubusercontent.com/xjtu-dzhz/dzhz/main/web/src/wasmJsMain/resources/icons/icon-512.png" width="112" alt="岱宗盒子" />

# 岱宗盒子

**西安交通大学开源校园应用平台**

岱宗盒子由西安交通大学在校学生开发并维护，整合课表、成绩、考勤、图书馆、校园卡、思源学堂等校内服务，<br/>
提供 Android、Windows 与 Linux 客户端。

<a href="https://github.com/xjtu-dzhz/dzhz/releases/latest"><img src="https://img.shields.io/github/v/release/xjtu-dzhz/dzhz?label=%E6%9C%80%E6%96%B0%E7%89%88&color=d4453b&style=flat-square" alt="最新版" /></a>
<a href="https://github.com/xjtu-dzhz/dzhz/stargazers"><img src="https://img.shields.io/github/stars/xjtu-dzhz/dzhz?label=Stars&color=f2b632&style=flat-square" alt="Stars" /></a>
<img src="https://img.shields.io/badge/Android-12%2B-3ddc84?logo=android&logoColor=white&style=flat-square" alt="Android 12+" />
<img src="https://img.shields.io/badge/Kotlin-Multiplatform-7f52ff?logo=kotlin&logoColor=white&style=flat-square" alt="Kotlin Multiplatform" />
<a href="https://github.com/xjtu-dzhz/dzhz/blob/main/LICENSE"><img src="https://img.shields.io/github/license/xjtu-dzhz/dzhz?label=License&color=4a6fa5&style=flat-square" alt="License" /></a>

<a href="https://dzhz.zyxf.top/xjtu-toolbox/apk/latest/app-release.apk"><b>下载安卓版（国内直链）</b></a>
&nbsp;·&nbsp;
<a href="https://github.com/xjtu-dzhz/dzhz/releases/latest">GitHub Releases</a>
&nbsp;·&nbsp;
<a href="https://dzhz.top">官网 dzhz.top</a>

</div>

<br/>

## 项目原则

**原生实现**　客户端基于 Kotlin Multiplatform 构建，不依赖网页封装。

**数据直连**　登录凭据与教务数据由客户端直接与学校系统交互，不经项目服务器中转。

**代码开源**　项目以 GPL-3.0 协议发布，源代码完全公开。

**开放扩展**　平台提供插件接口，校内组织与个人均可接入自有服务。

## 主要功能

<table>
<tr>
<td width="50%" valign="top">

**日程与学业**<br/>
多学期课表、调停补课、考试安排、桌面小组件；成绩与 GPA、考勤流水、请假销假、评教截止提醒。

</td>
<td width="50%" valign="top">

**校园生活**<br/>
校园卡与付款码、加餐券、场馆预订、活动报名签到；三校区图书馆座位查询、预约与签到。

</td>
</tr>
<tr>
<td valign="top">

**学习资源**<br/>
思源学堂作业、课件与直播回放，空闲教室、全校课程检索，仲英学辅资料，教务与学院通知聚合。

</td>
<td valign="top">

**小岱与社区**<br/>
内置校园 AI 助手「小岱」，用自然语言查课表、成绩和余额；基于 GitHub Discussions 的原生论坛，在 App 里就能发帖讨论。

</td>
</tr>
</table>

Android 为主，另有 Windows / Linux 桌面端；界面基于 MIUIX，适配平板、折叠屏与深色模式。

## 插件

校内组织与个人可将自有服务开发为插件，独立发布、独立维护，用户按需安装。

| | 适用场景 | 模板 |
|---|---|---|
| **原生插件** | 使用宿主原生组件构建界面，可为小岱提供本地工具 | [xjtu-dzhz/dzhz-plugin-template](https://github.com/xjtu-dzhz/dzhz-plugin-template) |
| **网页插件** | 已有网页服务，通过声明接入 | [xjtu-dzhz/dzhz-plugin-web-template](https://github.com/xjtu-dzhz/dzhz-plugin-web-template) |

开发说明见[插件文档](https://github.com/xjtu-dzhz/dzhz/blob/dev/docs/plugins.md)。可用插件可以在 Android 客户端的「插件 → 在线市场」中查看。

## 参与贡献

问题反馈与讨论请至 [Discussions](https://github.com/xjtu-dzhz/dzhz/discussions) 或应用内「社区」；代码贡献请参阅 [CONTRIBUTING.md](https://github.com/xjtu-dzhz/dzhz/blob/main/CONTRIBUTING.md)。

## 贡献者

<a href="https://github.com/xjtu-dzhz/dzhz/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=xjtu-dzhz/dzhz" alt="贡献者" />
</a>

<br/><br/>

<div align="center">
<sub>
本项目为学生自发的开源项目，非西安交通大学官方产品，与学校无隶属关系。<br/>
图标形象为「交小西」，版权归<a href="https://space.bilibili.com/3494379805215567">交小西制作组</a>所有，经授权使用。
</sub>
</div>
