# 研作 · Windows 版

研作是个人科研与团队协作工作台，用项目连接工作计划、学习、实验、资料与成果。

**当前整理版本：0.4.3 · 修订 13**。安装窗口显示 0.4.3，内部更新编号为 `0.4.3013`。

## 下载与安装

在 [Windows 发布页](https://github.com/Yipan97/yanzuo-releases/releases/tag/updates) 下载所需文件：

| 文件 | 用途 |
| --- | --- |
| [Yanzuo-Setup-x64.exe](https://github.com/Yipan97/yanzuo-releases/releases/download/updates/Yanzuo-Setup-x64.exe) | 首次安装、旧版覆盖升级的首选。 |
| [Yanzuo-Offline-Updates-x64.zip](https://github.com/Yipan97/yanzuo-releases/releases/download/updates/Yanzuo-Offline-Updates-x64.zip) | 离线分发，包含同一版完整安装程序、校验文件及最新更新包。 |

适用于 Windows x64。安装包包含 Python、文档工具和本地语义检索模型；工作台使用 Microsoft Edge WebView2，缺少运行时时按启动窗口提示安装。

1. 首次安装：运行安装程序，从开始菜单打开「研作」。
2. 已安装旧版：保存未提交内容，从托盘彻底退出研作，再运行新安装程序，沿用原安装位置与工作区。
3. 离线使用：完整解压 ZIP，运行其中的 `Yanzuo-Setup-x64.exe`。ZIP 中的程序与单独下载的安装程序一致。
4. 打开「帮助 → 关于与更新」，确认显示 **0.4.3 · 修订 13**。

默认工作区为 `%LOCALAPPDATA%\Yanzuo\workspace`，与程序目录分开。已有自定义工作区可从「工作区 → 选择已有工作区」继续使用；本机加密凭据由原 Windows 用户管理。

## 本版功能

| 功能 | 使用方式 |
| --- | --- |
| 项目画布 | 关联项目、任务、学习、实验、决策、总结和文件；拖动节点、连线、调整画布四边或四角，支持撤销与重做。 |
| 工作与学习计划 | 列表、显示星期的甘特图和一日时间轴配合使用；区分计划、实际与完成，点击相应位置编辑。 |
| 总结与邮件 | 按起止日期、颗粒度起草，结合工作记录和获准记忆，选择相关附件；通过对话优化草稿，逐项保存偏好，发送前确认。 |
| 实验规划与记录 | 与 AI 讨论简报和方案，审阅逐日安排；记录观察、偏离、测量与附件版本，支持 CSV/Excel 描述统计及可选 AI 解读。 |
| 科研助手 | 默认紧凑，支持拖动、缩放、收起和恢复；可选工作方法、科研技能及表达风格，候选计划修改先预览再采用。 |
| 画像、记忆与资料 | 按个人和项目维护画像、确认记忆、文件版本与文献；通过知识图谱和项目决策建立关联。 |
| 本地 Agent | 配对本人电脑，按目录接入 Codex、DeepSeek Harness 的可读项目资料和会话；预览后归档或整理记忆，SDK 兼容时可委派逐次本机确认的只读任务。 |
| 帮助与协作 | F1、网页帮助和 Windows 帮助菜单支持功能搜索与操作说明；保留团队项目、讨论和权限管理。 |

左侧导航和底部科研助手均可收起。外观可选择「极简科研」或「温暖手帐」，支持字号、字体与日夜模式。

## 第一次连接本地 Agent

1. 登录研作，打开「本地 Agent → 连接图解与字段说明」。
2. Windows 顶部选择「桌面 → 连接当前研作账户（推荐）…」，核对账户并在本机确认。
3. 分别添加 Codex、DeepSeek Harness，点「检测本机并填入」，再选择允许访问的具体项目目录。
4. 在本机授权窗口检查目录与任务许可。先列出资料，勾选后才读取正文；归档和记忆写入继续逐项确认。

手动配对的站点地址是研作网址；当前电脑可留空。账号、密码是研作登录信息。Codex、DSH 需另行安装并登录，部分旧 DSH SDK 需兼容运行时；研作安装包不附带这两套工具。协议连接成功与真实模型任务完成分别核验。

## 模型与邮件配置

在「模型与服务」分配模型、配置邮箱；「画像与记忆」维护研究背景和回复偏好。云模型需要联网，并使用相应服务商的账号与额度。先用少量资料核对输出，再用于正式任务。

## 更新方式

本发布采用 **仅保留最新版本** 的分发方式。旧版升级统一使用完整安装程序；离线 ZIP 也附带该程序。现有应用内更新器需要更新源同时提供当前旧版的完整恢复包，因此本套附件不提供旧版的一键在线或目录升级。

固定更新源地址为：

```text
https://github.com/Yipan97/yanzuo-releases/releases/download/updates/
```

该地址保留供客户端检查签名清单。只保留最新版时，后续版本继续通过完整安装程序升级；需要恢复跨版本一键更新时，维护者须重新提供所支持旧版的完整恢复包及对应签名条目。

## 文件校验

安装程序与离线 ZIP 分别提供 `.sha256`。例如在 PowerShell 中核对安装程序：

```powershell
Get-FileHash .\Yanzuo-Setup-x64.exe -Algorithm SHA256
```

将结果与 [安装程序校验文件](https://github.com/Yipan97/yanzuo-releases/releases/download/updates/Yanzuo-Setup-x64.exe.sha256) 比较。离线包使用对应的 [ZIP 校验文件](https://github.com/Yipan97/yanzuo-releases/releases/download/updates/Yanzuo-Offline-Updates-x64.zip.sha256)。更新包另外由研作内置公钥验证签名与内容摘要。

## 发布附件

每次按同一套版本上传以下 **7 个文件**：

1. `Yanzuo-Setup-x64.exe`
2. `Yanzuo-Setup-x64.exe.sha256`
3. `Yanzuo-Offline-Updates-x64.zip`
4. `Yanzuo-Offline-Updates-x64.zip.sha256`
5. `Yanzuo.Windows-0.4.3013-full.nupkg`
6. `releases.win.json`
7. `releases.win.signed.json`

更新清单仅引用 `0.4.3013` 的完整包。本轮显示版本保持 0.4.3。
