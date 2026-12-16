# AI 自动上架

**员工从这里开始**　安装并打开 [Orca](https://orca.dev/download) → 在本机助手里发[安装指令](#第一次安装指令) → 按提示登录 GitHub。

公司正式版 **v16**　·　[初期准备](#初期准备)　[第一次安装指令](#第一次安装指令)　[操作步骤](#操作步骤)　[技能表](#技能表)

## 初期准备

### 员工准备

| 项目 | 要求和入口 |
| --- | --- |
| 电脑 | **Windows 10 或 11，64 位系统，x64 处理器**。在「设置 → 系统 → 关于」查看[版本和系统类型](https://support.microsoft.com/zh-CN/Windows/Experience/find-information-about-your-windows-device)。Windows 7、8 / 8.1 和 32 位系统不适用。ARM64 版 Orca 另有安装包，本套工具尚未在 ARM 电脑上验收。 |
| 权限和空间 | 当前用户可安装软件、写入个人和临时目录，允许 Windows PowerShell 5.1 运行。**系统盘建议留 20 GB**，供程序、资料、索引和更新使用。新装 Codex 的独立空间检查要求可用空间超过 1.1 GB。 |
| 网络 | 能访问 [GitHub](https://github.com/)、[GitHub 文件下载](https://raw.githubusercontent.com/NDZDY106/listing-agent-start/main/SKILL.md)、软件下载和公司业务服务。公司网络限制下载时，联系 IT，见下方网络清单。 |
| Orca 和助手 | [下载 Orca](https://orca.dev/download) 选择 **Windows 10/11 x64**。安装后打开。[首次使用](https://orca.dev/docs/install)要选已登录、能在这台 Windows 电脑上执行操作的助手。使用 Codex 可看 [安装](https://developers.openai.com/codex/cli/) 和 [接入 Orca](https://orca.dev/docs/agents/codex)，账号由公司分配。 |
| 本人 GitHub | 备好本人账号、可收信的邮箱和已启用的验证方式。[没有账号先注册](https://github.com/signup)。无需提前报账号或申请权限。 |

### 公司负责人准备

| 项目 | 公司提供或确认 |
| --- | --- |
| 入组与审批 | 用[公司指定的负责人 GitHub 账号](https://github.com/login)登录。**员工先申请，负责人核对后审批**，系统发邀请。首次设置的审批口令换机沿用，员工无需设置。 |
| 知识库 | 核对 [Obsidian Sync](https://obsidian.md/account) 容量、[协作授权](https://obsidian.md/help/sync/collaborate)和库加密密码。由授权人按提示连接已有的「AI自动上架」库。[后台同步](https://obsidian.md/help/sync/headless)不要求打开桌面版。 |
| 紫鸟 CLI 和店铺 | [紫鸟 CLI](https://ai.ziniao.com/) · [开放平台](https://open.ziniao.com/) · [亚马逊卖家后台](https://sellercentral.amazon.com/)。核对员工权限、店铺全名、站点、卖家授权、会员和额度。 |
| 选品和图片 | [LinkFox](https://wiki.linkfox.com/integrations)、[Sorftime](https://www.sorftime.com/zh-CN/mcp/Codex) 授权和额度，以及对应店铺的[阿里云 OSS](https://oss.console.aliyun.com/) 配置。 |
| 模型和生成 | 公司分配助手账号及所需密钥。在 `ljh001` 选择各岗位的助手、模型和等级，分别确认文案、图片提示词和生图。 |
| 正式上架前 | 核实商品原件、合规依据、价格、库存、预算上限及最终审批人。安装不会自动付费或上架。 |

**自动安装**　程序检查并按需补装 GitHub CLI、Git、Python、Node.js、紫鸟 CLI、Obsidian 后台工具等。除本人 GitHub 外，业务账号和密钥由公司提供。只在官网或专用输入框填写，切勿发进聊天。

**公司网络清单**　允许 HTTPS 下载及登录，包括 GitHub 原文和发布附件、NuGet、Node.js、PyPI、npm、SourceForge、Hugging Face、紫鸟、Obsidian 和公司选用的助手服务。

## 第一次安装指令

在 **Orca 桌面端** 打开本机助手对话，复制整句发送。如果首页空白，先添加一个空的本地工作文件夹并[选择助手](https://orca.dev/docs/first-session)。无需手动下载公司安装包。

~~~text
请安装「AI 自动上架」。读取 https://raw.githubusercontent.com/NDZDY106/listing-agent-start/main/SKILL.md ，在这台电脑按步骤完成安装。需要我操作时，告诉我点哪里。
~~~

## 操作步骤

| 顺序 | 谁来做 | 具体操作 |
| --- | --- | --- |
| 1 · 开始安装 | 员工 | 在 Orca 发上面的指令。程序先检查电脑并安装接入工具。 |
| 2 · 登录 | 员工 | 按提示用本人 [GitHub](https://github.com/login) 登录。若显示一次性代码，只在 GitHub 官网输入并授权。**已有读写权限直接到第 6 步。** |
| 3 · 发申请 | 员工 | 看到「申请已复制」，粘贴到公司私聊发给负责人。复制失败时按提示复制两行申请。 |
| 4 · 审批 | 公司负责人 | 在 Orca 对总负责人说「加员工」，粘贴申请并核对身份。确认通过后系统发出邀请。 |
| 5 · 接受邀请 | 员工 | 用申请时的账号，在 [GitHub 通知](https://github.com/notifications) 或邀请邮件中点 **Accept invitation（接受邀请）**。程序自动复查读写权限。 |
| 6 · 安装公司版 | 程序 | 从公司 GitHub 下载正式版，核对签名并补装依赖。遇到登录或配置提示，按提示操作，缺资料找公司负责人。 |
| 7 · 检查结果 | 员工 | 在 **Orca → Bots → 自动上架 · 总负责人** 说「接手上架，检查我的电脑」。首次如提示[创建机器人](https://orca.dev/docs/bots)，只按提示创建这一个。 |

**怎么知道装好了**　看到正式版校验通过、GitHub 可读写，且总负责人能回复检查结果。原文同步、业务授权或模型仍有待办时，由总负责人提示补齐，完成前先不做正式上架。

**换电脑或中断**　重新发送同一句。等待约 15 分钟后提示超时时，接受邀请后再发一次，原账号已有权限无需重复申请。若提示文件校验失败，请保留原目录并联系负责人。

## 技能表

在总负责人对话里**直接发送编号**，再按提示补充信息。发送「技能表」可查看当前版本。正式版发布时，本页和技能表一起更新。

| 指令 | 用途 | 接下来可以这样说 |
| --- | --- | --- |
| `ljh001` | 设置岗位助手、模型、等级和 API | 只改文案模型，先让我看改动。 |
| `ljh002` | 查看授权账号或移除员工（仅主负责人） | 列出已授权账号和待接受的邀请。 |
| `ljh003` | 店铺绩效健康快报 | 看［店铺、站点］绩效，列出要处理的事。 |
| `ljh004` | 商品页面优化与更新 | 优化［店铺、站点、ASIN］，先给建议，别提交。 |
| `ljh005` | SKU 体检 | 查［店铺、站点、SKU］的利润、库存和退款。 |
| `ljh006` | 异常货件 | 列出［店铺、站点］的异常货件和原因。 |
| `ljh007` | 有库存却没在售的商品 | 找出［店铺、站点］有库存却没在卖的 SKU。 |

**授权名单**　只有当前登录公司指定负责人 GitHub 且通过本人确认，才能查看名单或移除账号。员工无权查看和移除。查看不会自动移除。

**也可以直接说**　「配置公司密钥」「同步到哪了」「我要审批」。记忆审批仅用于记忆和规则。
