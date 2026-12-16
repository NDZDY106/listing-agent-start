# AI 自动上架

Windows 10 / 11 x64　·　正式版 **v14**　·　[安装指令](#第一次安装指令)　[操作步骤](#操作步骤)　[技能表](#技能表)

## 初期准备

**员工准备本人 GitHub 账号、公司联系人和一台能联网、允许安装软件的 Windows 电脑。** 其他账号找公司领取。

| 要准备什么 | 去哪里 |
| --- | --- |
| 本人 GitHub，能收到邀请邮件 | [注册](https://github.com/signup) · [登录](https://github.com/login) · [查看邀请](https://github.com/notifications) |
| Orca 桌面版 | [官方下载，选 Windows 10/11 x64](https://orca.dev/download) · 空白电脑可用下方自动安装 |
| 能操作本机的助手，例如 Codex | [Orca 使用说明](https://orca.dev/docs/agents/codex) · [Codex 官方安装说明](https://developers.openai.com/codex/cli/) · [公司分配的 ChatGPT 账号登录](https://chatgpt.com/auth/login) |

<details>
<summary><b>公司负责人准备清单和官网入口（员工不用购买或自行申请密钥）</b></summary>

| 用途 | 公司准备 |
| --- | --- |
| 入组和审批 | 负责人用本人 [GitHub](https://github.com/login) 邀请员工。主审核人首次设置审批口令，换机用原口令。员工不用设置。 |
| 知识库 | 公司授权人确认 [Obsidian 账号和 Sync 容量](https://obsidian.md/account)、上架专用库及加密密码。[后台同步](https://obsidian.md/help/sync/headless) · [多人协作说明](https://obsidian.md/help/sync/collaborate)。同一目录只开一种同步。 |
| 店铺 | 分配 [紫鸟](https://www.ziniao.com/download/) 子账号和 [开放平台权限](https://open.ziniao.com/)，确认会员、额度、店铺全名和站点。[亚马逊卖家后台](https://sellercentral.amazon.com/) 授权，广告任务另核 [广告权限](https://advertising.amazon.com/)。 |
| 选品和数据 | [LinkFox 接入](https://wiki.linkfox.com/integrations) 的 API Key、[Sorftime](https://www.sorftime.com/zh-CN/mcp/Codex) 的 Account-SK 及可用额度。 |
| 模型和生成 | 在 `ljh001` 确认各岗位助手、模型和等级。**文案、图片提示词、生图分别选**。按所选渠道准备公司席位、[OpenAI API](https://platform.openai.com/api-keys) 或 [OpenLux](https://doc.openlux.ai/) 等公司批准的服务。 |
| 图片和业务 | [阿里云 OSS 控制台](https://oss.console.aliyun.com/) 的授权配置和店铺对应的存储桶。备齐产品原件、合规资料、价格库存、签字人和费用上限。 |

技术工具按需自动安装，不用手动配环境。[Git](https://git-scm.com/downloads/win) · [GitHub CLI](https://cli.github.com/) · [Node.js](https://nodejs.org/) · [Python](https://www.python.org/downloads/windows/) · [ExifTool](https://exiftool.org/)。

GitHub 以外的业务账号和密钥由公司提供。只在官方页面或私密输入框填写。密码、口令和密钥都不要发到聊天。

</details>

## 第一次安装指令

**已经能在 Orca 里用助手** → 新建本机对话，复制下面这一句发给它。

~~~text
请在这台电脑安装或接手「AI 自动上架」。读取 https://raw.githubusercontent.com/NDZDY106/listing-agent-start/main/SKILL.md 并按步骤执行。要我登录或接受邀请时，告诉我点哪里。
~~~

<details>
<summary><b>全新电脑，还没装 Orca 或助手？点这里自动安装</b></summary>

按 Windows 键，搜索并打开 **Windows PowerShell**。点下方代码右上角的复制按钮，粘贴，按回车。保持窗口打开，按提示登录。不用自己下载项目压缩包。

~~~powershell
& { $ErrorActionPreference='Stop'; [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12; $d=(New-Object Net.WebClient).DownloadData('https://raw.githubusercontent.com/NDZDY106/listing-agent-start/main/SKILL.md'); if([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($d)).Replace('-','') -ne '6d959f6f3cd8e236222663957ed4a41f029ff85cf543d87fd9d3e9fe98ba07d8'){throw '说明已更新或下载不完整。请刷新 GitHub 首页，重新复制最新指令。'}; $b=[Text.Encoding]::UTF8.GetString($d) -split '(?m)^~~~'; if($b.Count -ne 3 -or !$b[1].StartsWith("powershell")){throw '未找到唯一的安装指令。请联系公司负责人。'}; & ([ScriptBlock]::Create($b[1].Substring(10).Trim())) }
~~~

这条指令核对[本页安装技能](SKILL.md)后执行。只选一种装法。出现版本变化提示时，刷新本页重新复制。

</details>

## 操作步骤

1. **登录**　用本人 GitHub 完成浏览器授权。已获读写权限直接到第 3 步。
2. **入组**　看到「申请已复制」，粘贴到公司私聊发给负责人。负责人在 Orca 对总负责人说「加员工」，核对后邀请。你在 [GitHub 通知](https://github.com/notifications) 或邀请邮件里点 **Accept invitation（接受邀请）**。约 15 分钟内会自动复查，超时后重发安装指令。
3. **安装**　自动从公司 GitHub 拉取并核对正式版，按需补装工具。按提示登录公司分配的账号。缺权限或密钥找公司负责人。
4. **开工**　在 Orca → **Bots** 打开 **自动上架 · 总负责人**，发「接手上架，检查我的电脑」。还看不到时，先完成公司分配的 Codex 登录，重发安装指令。提示建机器人时按引导只建这一个。[Orca 机器人说明](https://orca.dev/docs/bots)

日常只找总负责人。查进度说「同步到哪了」，配置说「配置公司密钥」，审批说「我要审批」。换电脑或安装中断，重新用上面的指令。

## 技能表

在总负责人对话中发「技能表」。先单独发第一列指令，再按示例补充信息。前两项由负责人操作。

| 直接复制 | 做什么 | 接下来可以这样说 |
| --- | --- | --- |
| `新版 ljh001` | 岗位助手、模型、等级和 API 中转 | 只改文案模型，先让我看改动。 |
| `新版 ljh002` | 当前授权账号 | 列出已授权账号和待接受的邀请。 |
| `新版 ljh003` | 店铺绩效健康快报 | 看［店铺、站点］绩效，列出要处理的事。 |
| `新版 ljh004` | 商品页面优化与更新 | 优化［店铺、站点、ASIN］，先给建议，别提交。 |
| `新版 ljh005` | SKU 体检 | 查［店铺、站点、SKU］的利润、库存和退款。 |
| `新版 ljh006` | 异常货件 | 列出［店铺、站点］的异常货件和原因。 |
| `新版 ljh007` | 有库存却没在售的商品 | 找出［店铺、站点］有库存却没在卖的 SKU。 |

查看账号不会撤权，移除需 GitHub 主负责人核对确认。安装、查表和记忆审批都不会自动付费或上架。正式版和技能更新后，本页一起更新。
