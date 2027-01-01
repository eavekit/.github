<img src="img/banner.svg" width="100%" alt="屋檐 EaveKit">

屋檐是一套搭建网站和网站后台的开源工具。登录、备份、评论、检索等功能各做成一个插件，写一次，多个网站共用，需要哪个装哪个。

## 项目

<table>
<tr>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit"><img src="img/eavekit.svg" width="64" alt=""></a><br><b>屋檐框架</b><br>连接网站和插件，<br>管理接口、数据表<br>和定时任务</td>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/suntile"><img src="img/suntile.svg" width="64" alt=""></a><br><b>明瓦 SunTile</b><br>静态网站生成器，<br>用 Markdown<br>写文章</td>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/sunlatch"><img src="img/sunlatch.svg" width="64" alt=""></a><br><b>窗闩 SunLatch</b><br>通行密钥、<br>加密备份和<br>网页防护的公共库</td>
</tr>
</table>

## 开始使用

| 想做什么 | 从这里开始 |
|---|---|
| 先试一下 | [运行示例](https://github.com/eavekit/eavekit/blob/main/docs/start.md)，需要 Python 3.12 以上，几分钟完成 |
| 给自己的网站加后台功能 | [接入站点](https://github.com/eavekit/eavekit/blob/main/docs/connect-a-site.md)，再从[插件目录](https://github.com/eavekit/awesome-eavekit)选择插件 |
| 搭一个静态网站 | [明瓦的安装和使用](https://github.com/eavekit/suntile#安装和使用) |
| 写一个插件 | [插件模板](https://github.com/eavekit/eavekit-plugin-template)和[编写说明](https://github.com/eavekit/eavekit/blob/main/docs/write-a-plugin.md)，最简单的例子是[便签](https://github.com/eavekit/eavekit-plugin-notes) |

安装包只在各仓库的 Releases 发布，PyPI 和 npm 上的同名包不是官方发布，请勿安装。

## 插件

最新版本、要求的框架版本和完整清单，以[插件目录](https://github.com/eavekit/awesome-eavekit)为准。也可以在[官网插件页](https://www.muyangplus.top/projects/eavekit/plugins/)搜索和查看截图。插件管理默认从那里检查更新。

### 登录和安全

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-login"><img src="img/login.svg" width="64" alt=""></a><br><b>登录</b><br>无密码登录后台</td>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-access"><img src="img/access.svg" width="64" alt=""></a><br><b>权限</b><br>按角色管理<br>用户权限</td>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-sso"><img src="img/sso.svg" width="64" alt=""></a><br><b>单点登录</b><br>一个账号，<br>登录多个应用</td>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-visitor"><img src="img/visitor.svg" width="64" alt=""></a><br><b>访客登录</b><br>邮箱验证码<br>或 GitHub</td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-safety"><img src="img/safety.svg" width="64" alt=""></a><br><b>安全防护</b><br>限频、封禁<br>和操作记录</td>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-security"><img src="img/security.svg" width="64" alt=""></a><br><b>安全中心</b><br>识别可疑访问，<br>记录并告警</td>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-backup"><img src="img/backup.svg" width="64" alt=""></a><br><b>备份</b><br>加密备份，<br>定期恢复演练</td>
<td align="center" valign="top" width="25%"><a href="https://github.com/eavekit/eavekit-plugin-alerts"><img src="img/alerts.svg" width="64" alt=""></a><br><b>告警</b><br>发现异常，<br>及时通知</td>
</tr>
</table>

### 内容

<table>
<tr>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit-plugin-writing"><img src="img/writing.svg" width="64" alt=""></a><br><b>写作</b><br>编辑文章，<br>自动保存草稿</td>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit-plugin-publish"><img src="img/publish.svg" width="64" alt=""></a><br><b>发布</b><br>将内容提交<br>到 GitHub</td>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit-plugin-deploy"><img src="img/deploy.svg" width="64" alt=""></a><br><b>网站上线</b><br>发布新版本，<br>支持回退</td>
</tr>
<tr>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit-plugin-comments"><img src="img/comments.svg" width="64" alt=""></a><br><b>评论</b><br>审核、回复<br>和封禁</td>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit-plugin-collect"><img src="img/collect.svg" width="64" alt=""></a><br><b>收集</b><br>接收软件用户<br>自愿提交的内容</td>
<td align="center" valign="top" width="33.333333333333336%"><a href="https://github.com/eavekit/eavekit-plugin-sponsor"><img src="img/sponsor.svg" width="64" alt=""></a><br><b>赞助名单</b><br>同步爱发电赞助</td>
</tr>
</table>

### 文件和搜索

<table>
<tr>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-drive"><img src="img/drive.svg" width="64" alt=""></a><br><b>网盘</b><br>历史版本、<br>回收站和预览</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-photos"><img src="img/photos.svg" width="64" alt=""></a><br><b>照片识别</b><br>按人物、事件<br>和地点归类</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-transfer"><img src="img/transfer.svg" width="64" alt=""></a><br><b>快传</b><br>在设备之间<br>传文件和文字</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-downloads"><img src="img/downloads.svg" width="64" alt=""></a><br><b>软件下载</b><br>分发软件安装包</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-search"><img src="img/search.svg" width="64" alt=""></a><br><b>检索</b><br>全站搜索，<br>支持拼音和语义</td>
</tr>
</table>

### 管理和工具

<table>
<tr>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-manager"><img src="img/manager.svg" width="64" alt=""></a><br><b>插件管理</b><br>安装、更新<br>和卸载插件</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-mail"><img src="img/mail.svg" width="64" alt=""></a><br><b>邮件</b><br>为其他插件<br>发送邮件</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-visits"><img src="img/visits.svg" width="64" alt=""></a><br><b>访问统计</b><br>统计访客<br>和访问来源</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-database"><img src="img/database.svg" width="64" alt=""></a><br><b>数据库</b><br>查看容量<br>和各插件占用</td>
<td align="center" valign="top" width="20%"><a href="https://github.com/eavekit/eavekit-plugin-notes"><img src="img/notes.svg" width="64" alt=""></a><br><b>便签</b><br>记录简短便签</td>
</tr>
</table>

## 参与

改框架看[参与开发](https://github.com/eavekit/eavekit/blob/main/docs/contribute.md)，站点和插件共同遵守的规则见[协议](https://github.com/eavekit/eavekit/blob/main/PROTOCOL.md)。问题和建议请提交到对应仓库的 Issues。
