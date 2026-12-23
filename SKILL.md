---
name: listing-agent-start
description: 仅在员工或公司主负责人明确要求在本机安装电商项目或接续中断的安装时使用。本人登录和审批，不代签、充值或提交商品。
---

# 电商项目 · Orca 安装指引 · v72

## 安装与接续

1. 只在本人 Windows 电脑的「电商负责人」Bot 原主聊天执行。已有机器人沿用原主聊天，不另建。先核对机器人、电脑和项目。重名、两名并存、身份或绑定不符时停下，不重建、不换绑。
2. 先由本人确认公司授权专机、指定助手、仅你、关闭分享、完全访问及当前主聊天权限。完全访问允许执行命令和修改项目外的文件。由本人在本机器人首页的「自动化」下暂停巡视（Look around），保留 Bots 启用、原机器人和项目后台运行。不暂停正常任务、同步和提醒。不代改权限、分享或巡视设置。
3. 先核对本地原 Bot。只对本次新建且创建时未选项目，或能核实尚在首次绑定前的中断安装，在原机器人设置 → 项目等目录加载完整，核对「绑定项目」当前显示「无（独立）」。只读当前值，勿点选「无」。可由原机器人用 Orca 官方计算机控制核对，不可用时请本人核对。只有同时核实首次未绑定和当前显示值才取本机名册内唯一原 Bot 的 ID，执行下方脚本时传 -FirstStandaloneBotId 及该 ID。不要让本人复制编号。已有绑定时省略该参数。无法核对、旧绑定丢失或不符就停，不凭工作区键推断，不重绑。
   用 Windows PowerShell 5.1 按 UTF-8 原样运行下方唯一的代码块，在同一进程分段读取进展。不把长脚本或编码全文拼进启动参数。如执行策略允许用 -File，临时脚本须用带 BOM 的 UTF-8，结束后仅清理本次脚本。不绕过执行策略。复用原项目，勿用机器人自带目录，勿覆盖冲突目录。不要让用户粘贴代码或另发检查指令。
4. 出现「等待绑定」时，仅在 Orca 官方计算机控制可用、目标与位置唯一时读取当前界面。进入「设置 → Bots → 该机器人 → 项目 → 绑定项目」，只在空白时选择刚登记的项目。新机为「电商项目」，旧机按核实的原路径选择。不能操作就立即告诉本人点选路径。绑定不符就停，不操作其他项目或编辑 Orca 内部配置。
5. 绑定确认后再按本机提示登录 GitHub。员工用个人账号，主负责人用公司指定的原账号。已有登录核对用户名，不符即停。已有读写权限跳过申请和邀请。只读或原权限失效先核对。新员工无项目权限且无邀请时才按提示首次申请，核对第二行用户名，原两行私发公司主负责人。已申请不重发。已有邀请用同一账号从 GitHub 通知或邮件接受，等待复查。
6. 绑定和邀请分别等待约 15 分钟并自动复查。等待中不重发。明确超时退出后，先完成对应操作，再回原主聊天重发第一次安装指令全文。安装中断先查原回执，版本变化重读最新说明。普通重启接续原单，目录冲突保留现场。
7. 由公司在本次安装进程指定 HTTP CONNECT 代理，不接受账号或口令。未提供时暂停联网，不用本机直连或旧安装指令。重启、恢复和续装不自动换线。提前说明可能弹出的本人登录、确认和添加代理页。等安装回执分别说明本机安装、日常经办和业务待核项。先免费检查，结果不明先查原单，不代签、不试扣、不重复请求或提交。公开说明待核时以本机回执为准。

## 需要我

### 使用官方账号前

**添加代理**

**员工**　公司主负责人统一指定线路。员工只能查看状态，不能添加或切换。未分配时可继续安装接入，业务需等授权和出口核实。

加入私库后，每台新电脑登记一次。已申请请等待确认，无需重发。未申请请在电商负责人的原主聊天说「配置本机服务」，点「生成本机设备申请」，仅私发给公司主负责人。

**公司主负责人**　首次安装按提示在电商负责人 Bot 内添加代理。在公司账号页核对员工和设备，检查接收范围，确认后签发。更换默认代理后，在公司账号页确认分配。仅本机可用的地址不能分给其他电脑。原机和新机分别核实接收结果。

首次接入核实身份和公司版本。查看和填写本地设置无需等待知识库同步。

日常在 Windows 版 Orca 中，进入原机器人「电商负责人」，在电商工作台点「设置」→「网络」。已有线路时点「添加代理」增加备选。

- 填主机和端口。默认选 SSH，再填用户名。SSH 密码选填，留空使用现有密钥。
- 也可选 HTTP、HTTPS 或 SOCKS5。代理账号和密码选填。需要认证时两项一起填，免认证时两项都留空。HTTP 和 SOCKS5 请使用可信网络。不要把登录信息、线路或截图发到聊天。
- 点一次「添加」，检查通过后自动保存。未设线路时，首条代理作为项目默认线路。已有线路时只加入列表，不切换。失败不保存，按提示核对后由本人重试。

**切换线路**

以下操作仅限公司主负责人。

已有线路时，先选范围，再选已保存的代理，由本人手动切换。非默认范围可选「跟随项目」。「检查当前代理」只测试当前线路，不保存、不切换。

- 默认不使用本机网络。安装只用公司指定代理，已有线路的设备在原项目接续。
- 仅当聊天无法联网时，双击「电商项目」文件夹里的「网络设置」，联网后点「重新核对」。核实负责人后，填代理并点「设为默认」可恢复线路。原本机例外停用，其他指定代理保留。员工线路须回 Bot 确认分配。未核实本人和原项目，不改设置。重启或换助手沿用已保存的线路。升级后仍显示「待选择」，先核对原请求与保存结果，勿重复添加。线路不可用时保留进度，暂停相关任务，不自动切回本机。
- 添加或切换后看本次回执。项目的外部调用使用公司指定代理，不改系统或其他项目的网络。原主聊天和托管助手的出口仍待核实。无法核实的任务会暂停，不自动切回本机。
- 在工作台「设置」里切换页面，操作都在同一个页签。显示待核时勿重复打开或提交。

### 登录和授权

工作台使用公司账号和密码，员工由公司主负责人分配账号。首次安装和访问公司私库仍需要本人的 GitHub 登录和设备授权。验证码只在官方窗口填写，密码只在本人登录页填写。

安装时，后台自动准备原知识库。首次连接时，由公司授权人按提示在官方窗口登录，只连接已有库。不要新建同名库。连接是否成功、资料是否收齐，分别看回执。

安装、线路、登录、授权和实测分开核对。身份未核实只看业务说明。未实测如实标明，缺项只暂停相应步骤。补齐后可主动说「免费复查首装缺项」，仅查本机和免费目录，不试单。

### 负责人换电脑

先核对原 Bot、电脑和项目，绑定不符先停，勿另建或换绑。用同一条安装指令和公司指定的原 GitHub 账号，核实身份与读写权限后跳过员工申请和邀请。若提示申请或重设密码，停下核对原身份和公司记录。

换机仍用原知识库。若提示未连接，请公司授权人在本项目打开「连接知识库」。需要解密时，只在官方窗口输入原库加密密码。原主负责人沿用原密码。原库资料收齐后核对回执，本机登录和授权另核。查不到原批次回原经办电脑核对，勿重建或重发。

### 待办与申请

需要本人操作时说清下一步及缺权限找谁。只在原机器人首页更新对应待办，未回读不报送达。本人询问时才只读核对待办，不在聊天里触发投递。完整入组申请仅在已核实的 GitHub 主负责人原主聊天按项目指引处理，不转述、不入库、不重复邀请。等待下载或同步时不催促。本人拒绝、超时或断线后，先核对原请求和实际回执。

## 日常使用

重启先核对原项目、本人权限、原任务和回执。在电商工作台按本人权限点选功能，续办沿用原单，只问缺项。只向核实的 GitHub 主负责人展示管理事项，不能凭口头声明或仓库写权限推断。核对文件前让本人在本机选择原件，勿在聊天中收集路径。

本人明确选定原件后再核对，不索要文件路径。交接不算执行，文件核对不算实时查询。按原工作单核对经办人、店铺、选品、货源、费用、最终版本和回执。点选功能不授权付费或上架。员工只能查询自己的上报，只有 GitHub 主负责人能核对公司账。上报按本人原话核对，不转发正文。提醒、上报、记账分别核实。

### 打开电商工作台

在「电商负责人」的主聊天说「打开工作台」。服务没开会自动启动，已经开着就回到原页。Orca 重启后，项目同步会尝试接回原页，原页已关时再说同一句。只恢复页面，不重发任务。

负责人和员工安装时都会检查 Windows 助手组件。已安装的官方启动器缺件时，通过指定线路自动补齐同一版本，不改账号。

工作台只用一个页签。用本人公司账号和密码登录。点「全部功能」按名称办理业务，点「设置」在原页切换。岗位、店铺、选品和网络分开管理。表单和预览由电脑处理，外部服务走公司代理。点选功能不授权付费、修改店铺或提交商品。

同一台电脑上切换窗口或长时间未操作，工作台仍保持登录。主动退出、Orca 重启或身份改变后重新登录。连接中断时点「重新连接」。提交后没收到结果，先在原单查进度，避免重复扣费。

日常只显示本人有权使用的内容。确认商品和提交各按原单核对。缺少代理或授权，只暂停受影响的步骤。

### 选品与自动更新

- **选品**　点「选品」，选择「自动选品」或「手动提交商品链接」。自动再问数量和要求。手动只贴一条单件商品的公开 HTTPS 详情长链接，无需安装插件。勿发短链、后台地址或含私密参数的链接。未知链接不自动打开。能识别链接不代表支持查新，不保证所有平台都可读取。缺依据时核对原站同款资料。
- **登录后续办**　页面要求登录时只暂停此款，本人去对应平台官方页面登录，不发账号或会话凭据。回工作台，在原单核对同一平台、同一站点、同一卖家、同一款和规格。仅按提示重贴原链接。登录不能补足授权或额度。各平台字段、计价和规格分开核对，缺项说明原因，不跳过、不代填。
- **程序更新**　公司验证并发布新版后，在线电脑自动接收。执行中的步骤会先收尾，更新完成后回到原单查进度。离线电脑重连后补齐。有未核对的扣费或提交时，先查原回执。旧版电脑首次接入自动更新时，可点「全部功能」→「程序更新」→「检查并更新」。若提示「需要完整启动」，请从原目录接续，勿重装。
- **公司配置**　员工登录自己的公司账号。登记设备自动接收获准的配置。密码变更后用新密码登录。工作记忆经公司确认后单独同步。个人登录、验证码和云账号主密钥不分发。
- **公司资料**　用本人公司账号查看获准资料。工作台自动检查更新，不用手动同步。未完成的任务和未核实的资料会保留。个人登录、验证码和云服务管理权限不分发。
- **自动清理**　程序只清理能确认归属的旧副本和缓存，保留上一份可恢复的版本。清理记录保留 30 天。原件和正在使用的文件会保留。
- **工具动态**　项目内兼容的工具补丁独立检查。新功能建议由公司主负责人决定，验证完成再发布。
- **自动清理**　安装成功后核对本项目的安装缓存。升级完成后保留上一可恢复版本，清理已核实的旧副本。无需手动删除项目文件。

工作问题、纠错和经验先按本项目 AGENTS.md 进行专项分流，早于普通检索和收集。只传脱敏问题类型，不传原信、链接、店名、账号、附件或登录信息。工具缺失、未核实或依据不齐即暂停，不能改走普通收集。遵守返回的强制路径。原文只限专项授权范围，其他人只读获准的签发总结。GitHub 主负责人复核批准前不得签发或分发。通知、分流结果和首页回复均不授权。

### 进度反馈

遇到阻塞时保留原单和回执，继续处理不受影响且已获授权的事项。简述已完成的步骤、谁在处理和恢复条件。仅在有实际执行记录时报告正在运行。

~~~powershell
param([string]$FirstStandaloneBotId='',[string]$InstallProxy=$env:LISTING_FIRST_INSTALL_PROXY)
& {
 $ErrorActionPreference='Stop'
 $ProgressPreference='SilentlyContinue'
# 已关联的完整签发件优先在原目录本机核对，其他路径仍需指定代理。
$listingModules=[Environment]::GetEnvironmentVariable('PSModulePath','Process')
try{
 $listingWinModules=[IO.Path]::Combine([Environment]::SystemDirectory,'WindowsPowerShell','v1.0','Modules')
 if([IO.Directory]::Exists($listingWinModules)){
   $env:PSModulePath=$listingWinModules+';'+$listingModules
 }
 if(!(Get-Command 'Get-FileHash' -CommandType Function,Cmdlet -ErrorAction SilentlyContinue)){
    throw 'Windows 文件校验工具缺失。请让公司 IT 核对 Windows PowerShell 5.1，确认后在原机器人继续。'
 }
 if($env:GH_TOKEN -or $env:GITHUB_TOKEN -or ($env:GH_HOST -and $env:GH_HOST -ne 'github.com')){throw '当前终端使用了其他账号配置。请改用本人的普通 Windows 登录环境，不要复制令牌。'}
 [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
function Confirm-ListingWindows {
 if($env:OS -ne 'Windows_NT' -or -not [Environment]::Is64BitOperatingSystem){throw '本套工具需要 Windows 10 或 11 的 64 位系统和 x64 处理器。请在「设置 → 系统 → 关于」检查系统类型。'}
 if($PSVersionTable.PSVersion -lt [version]'5.1'){throw '系统脚本环境版本过低，请由公司 IT 检查 Windows PowerShell 5.1。'}
 try{$build=[int](Get-ItemPropertyValue -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -Name CurrentBuildNumber -ErrorAction Stop)}
 catch{throw '未能核实 Windows 版本，请联系公司 IT。尚未开始安装。'}
 if($build -lt 10240){throw '请使用 Windows 10 或 11 的 x64 电脑。Windows 7、8 和 8.1 不适用。'}
 $cpu=if($env:PROCESSOR_ARCHITEW6432){$env:PROCESSOR_ARCHITEW6432}else{$env:PROCESSOR_ARCHITECTURE}
 if($cpu -ne 'AMD64'){throw '请使用 Windows 10 或 11 的 x64 电脑。'}
 foreach($dir in @($env:USERPROFILE,$env:LOCALAPPDATA,[IO.Path]::GetTempPath())){
   if(!$dir -or !(Test-Path -LiteralPath $dir -PathType Container)){throw '找不到当前用户的文件夹或临时目录，请让公司 IT 检查 Windows 用户配置。'}
   $probe=Join-Path $dir ('.listing-write-'+[guid]::NewGuid().ToString('N')+'.tmp')
   try{$testFile=[IO.File]::Open($probe,[IO.FileMode]::CreateNew,[IO.FileAccess]::Write,[IO.FileShare]::None);$testFile.Dispose();[IO.File]::Delete($probe)}
   catch{throw '当前 Windows 用户不能写入安装目录或临时目录。请让公司 IT 开通本人目录写入权限。'}
 }
}
Confirm-ListingWindows
function Confirm-ListingOrca {
 $session=[Diagnostics.Process]::GetCurrentProcess().SessionId
 $expected=Join-Path $env:LOCALAPPDATA 'Programs\orca\Orca.exe'
 $elsewhere=$false
 $apps=Get-Process -Name 'Orca' -ErrorAction SilentlyContinue
 foreach($p in $apps){
   try{
     if($p.SessionId -ne $session -or !$p.Path){continue}
     if($p.Path -ine $expected){$elsewhere=$true;continue}
     $folder=Split-Path -Parent $p.Path
     if((Test-Path -LiteralPath (Join-Path $folder 'resources\bin\orca.exe') -PathType Leaf) -and (Test-Path -LiteralPath $p.Path -PathType Leaf)){return}
   }catch{continue}
 }
 if($elsewhere){throw 'Orca 已打开，但安装位置与公司配置不符。请让公司 IT 核对当前 Windows 用户的默认安装位置，保留原项目和聊天。'}
 if(Test-Path -LiteralPath $expected -PathType Leaf){throw '请打开当前 Windows 用户默认安装的 Orca。若已经打开，请让公司 IT 核对 Orca 是否安装完整。'}
 throw '先安装并打开 Orca，再回原主聊天发送安装指令。官方下载 https://orca.dev/download'
}
Confirm-ListingOrca
 Write-Host '正在核对本机的电商项目。'
function Confirm-ListingRecoveryZip([string]$Root,[string]$Hash,[bool]$Required){
 # 不把未知缓存当作下载目标。中断接续只读原有、可核对的工具原包。
 if($Root -cnotmatch '\A[A-Za-z]:\\.+\\ListingFirstAccess\z' -or [IO.Path]::GetFullPath($Root) -cne $Root -or
    $Hash -cnotmatch '\A[a-f0-9]{64}\z'){throw '未能核对本机原缓存位置。'}
 $here=[IO.Path]::GetPathRoot($Root)
 foreach($step in $Root.Substring($here.Length).Split('\')){
   $here=Join-Path $here $step
   if(![IO.Directory]::Exists($here)){
     if(!$Required -and $here -ceq $Root -and ![IO.Directory]::GetFileSystemEntries([IO.Path]::GetDirectoryName($Root),'ListingFirstAccess').Length){return}
     throw '未能核实原缓存目录，已保留现场。'
   }
   if([IO.File]::GetAttributes($here) -band [IO.FileAttributes]::ReparsePoint){throw '请使用本机普通缓存目录。'}
 }
 $name=$Hash+'.zip'
 $items=[IO.Directory]::GetFileSystemEntries($Root,$name)
 if(!$items.Length -and !$Required){return}
 if($items.Length -ne 1 -or [IO.Path]::GetFileName($items[0]) -cne $name){throw '缺少锁定的便携工具原包。请保留原项目与缓存，请公司主负责人核对。'}
 $file=Get-Item -LiteralPath $items[0] -Force -ErrorAction Stop
 if($file.PSIsContainer -or $file.LinkType -or ($file.Attributes -band [IO.FileAttributes]::ReparsePoint) -or
    (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop).Hash -ine $Hash){throw '便携工具原包存在冲突，不覆盖原缓存。请联系公司主负责人。'}
}
function Get-ListingFolder {
 $selected=Get-Location
 if($selected.Provider.Name -ne 'FileSystem'){throw '请在 Orca 中打开本机的 电商项目文件夹。'}
 $folder=Get-Item -LiteralPath $selected.ProviderPath -Force -ErrorAction Stop
 if(!$folder.PSIsContainer -or $folder.Name -cnotin @('电商项目','AI自动上架') -or !$folder.Parent -or $folder.FullName -notmatch '^[A-Za-z]:\\'){
    throw '项目路径已变化。请让公司主负责人核对原位置。'
 }
 if($folder.FullName -match '[\x00-\x1f"$&`|;%]'){throw '文件夹位置含特殊符号。请放在普通本地路径下，例如数据盘根目录的「电商项目」。'}
 for($a=$folder;$null -ne $a;$a=$a.Parent){
   if($a.Attributes -band [IO.FileAttributes]::ReparsePoint){throw '所选文件夹使用了链接或重定向，请使用本地普通文件夹。'}
 }
 $manifest=Join-Path $folder.FullName '交接版本.json'
 $marker=Join-Path $folder.FullName '.listing-incomplete.json'
 $installed=Test-Path -LiteralPath $manifest -PathType Leaf
 $partial=Test-Path -LiteralPath $marker -PathType Leaf
 if(($installed -or $partial) -and !$listingBotChoice.Repo){
    throw '已发现清单或中断记录，尚未核实原绑定。已保留现场，不自动登记或换绑。'
 }
 if(!$installed -and !$partial -and $folder.Name -cne '电商项目'){throw '首次安装请使用「电商项目」。旧目录只供原安装接续，现有资料已保留。'}
 if(!$installed -and !$partial -and @([IO.Directory]::EnumerateFileSystemEntries($folder.FullName) | Select-Object -First 1).Count){
    throw '这个同名目录里已有其他资料。已保留原件，请让公司主负责人确认项目位置，切勿清空。'
 }
 $stage='';$pending=''
 foreach($file in @($manifest,$marker)){
   $exists=if($file -ceq $manifest){$installed}else{$partial}
   if(!$exists){
     if([IO.Directory]::GetFileSystemEntries($folder.FullName,[IO.Path]::GetFileName($file)).Length){throw '安装记录类型不符，已保留现场。'}
     continue
   }
   $item=Get-Item -LiteralPath $file -Force -ErrorAction Stop
   if($item.PSIsContainer -or $item.LinkType -or ($item.Attributes -band [IO.FileAttributes]::ReparsePoint) -or
      $item.Name -cne [IO.Path]::GetFileName($file) -or $item.Length -ge 1200000){throw '未能核实上次安装记录，资料已保留。'}
   if($file -ceq $marker){
     if($item.Length -gt 400){throw '安装记录不完整，已保留现场。'}
     $pending=[Text.UTF8Encoding]::new($false,$true).GetString([IO.File]::ReadAllBytes($marker))
     if($pending -cnotmatch '\A\{"stage":"(Listing-Setup-[a-f0-9]{12})","sha":"([a-f0-9]{64})"\}\z'){throw '上次安装记录不完整。请联系公司主负责人，勿覆盖资料。'}
     $stage=$Matches[1];$recordHash=$Matches[2]
     if($installed -and (Get-FileHash -LiteralPath $manifest -Algorithm SHA256 -ErrorAction Stop).Hash -ine $recordHash){throw '上次安装记录与本机清单不一致，已保留现场。'}
   }
 }
 $probe=Join-Path $folder.FullName ('.listing-write-'+[guid]::NewGuid().ToString('N')+'.tmp')
 try{$handle=[IO.File]::Open($probe,[IO.FileMode]::CreateNew,[IO.FileAccess]::Write,[IO.FileShare]::None);$handle.Dispose();[IO.File]::Delete($probe)}
 catch{throw '没有所选项目的写入权限。请联系公司 IT 检查文件夹权限。'}
 return [pscustomobject]@{Path=$folder.FullName;Installed=$installed;Stage=$stage;Pending=$pending}
}
function Read-ListingOrca([string[]]$Words) {
 $cli=Join-Path $env:LOCALAPPDATA 'Programs\orca\resources\bin\orca.exe'
 if(!(Test-Path -LiteralPath $cli -PathType Leaf)){throw '请让公司 IT 核对 Orca 在当前 Windows 用户默认位置的安装是否完整。'}
 try{
   $raw=& $cli @Words --environment local --json 2>$null
   if($LASTEXITCODE -ne 0){throw 'cli'}
   $j=($raw -join [Environment]::NewLine)|ConvertFrom-Json
   if($j.ok -ne $true -or !$j.result){throw 'invalid'}
   if($Words[1] -ne 'add'){
      Assert-ListingComplete $j
      Assert-ListingComplete $j.result
   }
   return $j.result
 }catch{throw '暂时无法核对 Orca。请保持本机 Orca 打开，在同一机器人继续。'}
}
function Get-ListingDisks {
 $local=@([IO.DriveInfo]::GetDrives())
 if(@($local | Where-Object {$_.DriveType -eq [IO.DriveType]::Fixed -and !$_.IsReady -and $_.Name -match '^[A-Za-z]:\\$'}).Count){
   throw '固定资料盘尚未就绪，暂时无法排除已有安装。请先核对原磁盘。'
 }
 return @($local | Where-Object {
   $_.DriveType -eq [IO.DriveType]::Fixed -and $_.IsReady -and $_.Name -match '^[A-Za-z]:\\$'
 } | Sort-Object -Property @{Expression={$_.AvailableFreeSpace};Descending=$true},Name)
}
function Select-ListingPath($Repos) {
 $disks=@(Get-ListingDisks)
 $names=@('电商项目','AI自动上架')
 if($Repos -isnot [array]){throw '未取得完整的项目清单。'}
 foreach($row in $Repos){
    Assert-ListingComplete $row
    if($row.id -isnot [string] -or !$row.id.Trim() -or
       ($row.kind -eq 'folder' -and ($row.path -isnot [string] -or !$row.path.Trim()))){throw '项目条目不完整。'}
 }
 $found=@($Repos|Where-Object {$_.displayName -in $names -or ($_.path -and [IO.Path]::GetFileName(([string]$_.path).TrimEnd('\')) -in $names)})
 if($found.Count -gt 1){throw '已有多个电商项目或旧版项目。请核对原绑定，不要另建。'}
 $boundKey=$listingBotChoice.Repo
 if($boundKey -and ($found.Count -ne 1 -or $found[0].id -cne $boundKey -or
    @($Repos|Where-Object {$_.id -ceq $boundKey}).Count -ne 1)){throw '未能唯一核实原项目登记。'}
 $paths=@()
 if($found.Count -eq 1){
    $f=$found[0];$p=[string]$f.path
    if(!$f.id -or $f.kind -ne 'folder' -or $p -notmatch '^[A-Za-z]:\\' -or
       [IO.Path]::GetFileName($p) -cnotin $names -or [IO.Path]::GetFullPath($p) -ne $p -or
       @($disks|Where-Object {$_.Name -eq [IO.Path]::GetPathRoot($p)}).Count -ne 1 -or
       !(Test-Path -LiteralPath $p -PathType Container -ErrorAction Stop)){throw '已登记的电商项目位置不可用。请核对原目录，不新建副本。'}
    $paths+=$p
 }
 # 只在初选时发现其他盘根目录。已有绑定按唯一项目登记和原工作区复核。
 if(!$boundKey){
 foreach($d in $disks){
   foreach($label in $names){
     $candidate=Join-Path $d.Name $label
     if(Test-Path -LiteralPath $candidate -ErrorAction Stop){
       if($paths -notcontains $candidate){$paths+=$candidate}
     }
   }
 }
 }
 if($paths.Count -gt 1){throw '发现多个电商项目或旧版目录。已保留原文件，请核对原项目。'}
 if($paths.Count -eq 1){
    $p=$paths[0]
    $folder=Get-Item -LiteralPath $p -Force -ErrorAction Stop
    if(!$folder.PSIsContainer -or $folder.FullName -ne $p -or $folder.Name -cnotin $names -or
       ($folder.Attributes -band [IO.FileAttributes]::ReparsePoint)){throw '原目录不可用，请核对位置，不要另建。'}
    return $p
 }
 foreach($d in $disks){
   $p=Join-Path $d.Name '电商项目'
   try{
      if($d.AvailableFreeSpace -le 0){continue}
      $created=New-Item -ItemType Directory -Path $p -ErrorAction Stop
   }catch{
      if(Test-Path -LiteralPath $p -ErrorAction SilentlyContinue){throw '项目位置在安装时发生变化，已保留原目录。请核实后从原主聊天继续。'}
      continue
   }
   if(!$created -or $created.FullName -ne $p -or ($created.Attributes -band [IO.FileAttributes]::ReparsePoint)){throw '新目录未通过核对。请联系公司 IT 检查硬盘和项目位置。'}
   try{
      Push-Location -LiteralPath $p -ErrorAction Stop
      try{$checked=Get-ListingFolder}finally{Pop-Location}
      if($checked.Path -ne $p -or $checked.Installed -or $checked.Stage){throw 'new_directory_changed'}
   }catch{
      try{
         $current=Get-Item -LiteralPath $p -Force -ErrorAction Stop
         if(!$current.PSIsContainer -or $current.FullName -ne $created.FullName -or $current.CreationTimeUtc -ne $created.CreationTimeUtc -or
            $current.Name -cne '电商项目' -or $current.Parent.FullName -ne $d.Name -or
            ($current.Attributes -band [IO.FileAttributes]::ReparsePoint)){throw 'new_directory_changed'}
         # 仅可撤销本次刚建立且仍为空的目录。不递归，出现任何文件都保留。
         [IO.Directory]::Delete($current.FullName,$false)
      }catch{throw '新目录无法写入或已出现其他内容。已保留现场，请让公司 IT 核对目录权限后在原主聊天继续。'}
      continue
   }
   if($d.AvailableFreeSpace -lt 20GB){Write-Host '可用空间不足建议值 20 GB，请留意本机剩余空间。'}
   return $p
 }
 throw '未找到可写的本地硬盘。请让公司 IT 给电商项目目录开通写入权限。'
}
$listingBotChoice=@{}
function Assert-ListingComplete($Value) {
 if($null -eq $Value -or $Value.redacted -or $Value.partial -or $Value.limited -or
    $Value.truncated -or $Value.hasMore -or $Value.nextCursor -or $Value.error -or $Value.errors){
    throw 'Orca 只返回了部分信息，保留原机器人和项目，待完整核对。'
 }
}
function Get-ListingBot {
 $list=Read-ListingOrca @('bot','list')
 foreach($row in $list.bots){
    Assert-ListingComplete $row
    if($row.name -isnot [string] -or !($row.name.Trim())){throw '机器人清单不完整，请先核对。'}
 }
 $bots=@($list.bots|Where-Object {$_.name -is [string] -and ($_.name -ceq '电商负责人' -or $_.name -ceq '自动上架 · 总负责人')})
 if($bots.Count -ne 1 -or $bots[0].paused -ne $false -or !$bots[0].id -or
    $bots[0].specialty -isnot [string] -or
    ($bots[0].specialty -cnotlike '我是电商项目的电商负责人 Bot，只处理本机绑定的电商项目。首次安装按公司指引执行，日常先读项目 AGENTS.md*' -and
     $bots[0].specialty -cnotlike '我是 AI 自动上架项目的电商负责人 Bot，只处理本机 AI自动上架 项目。首次安装按公司指引执行，日常先读项目 AGENTS.md*')){
    throw '请核对「电商负责人」或旧名「自动上架 · 总负责人」的身份和启用状态。必须唯一，重名或两者并存请先核对，不要再建。'
 }
 $id=$bots[0].id
 if($id -isnot [string] -or $id -cnotmatch '^[0-9a-f-]{36}$' -or $bots[0].paused -isnot [bool] -or
    @($list.bots|Where-Object {$_.id -ceq $id}).Count -ne 1 -or
    ($listingBotChoice.Id -and $listingBotChoice.Id -cne $id)){throw '未能核实同一台电脑上的原机器人，请停止并核对。'}
 $listingBotChoice.Id=$id
 $listingBotChoice.Name=$bots[0].name
 return $id
}
function Get-ListingBinding {
 $null=Get-ListingBot
 $state=Read-ListingOrca @('bot','tools','--bot',$listingBotChoice.Id)
 if(($state.PSObject.Properties.Name -contains 'botId') -and $state.botId -cne $listingBotChoice.Id){
    throw '项目绑定回执与原机器人不符，请核对原主聊天。'
 }
 if(!($state.PSObject.Properties.Name -contains 'hostMcpWorkspaceKey') -or
    $state.hostMcpWorkspaceKey -isnot [string] -or !$state.hostMcpWorkspaceKey.Trim()){
    throw '未收到有效的项目绑定，请核对原机器人和项目。'
 }
 $workspace=$state.hostMcpWorkspaceKey
 if($workspace -cmatch '^folder:'){
    if($workspace -cnotmatch '^folder:[a-f0-9]{8}-(?:[a-f0-9]{4}-){3}[a-f0-9]{12}$' -or
       $workspace -ceq ('folder:'+$listingBotChoice.Id) -or
       $FirstStandaloneBotId -cne $listingBotChoice.Id -or $state.projectId -or
       $listingBotChoice.Repo -or ($listingBotChoice.Home -and $listingBotChoice.Home -cne $workspace)){
       throw '未核实本次初装机器人和独立工作区。请核对原机器人绑定，不要另建或换绑。'
    }
    $listingBotChoice.Home=$workspace
    return ''
 }
 if(($FirstStandaloneBotId -and !$listingBotChoice.Home) -or
    ($listingBotChoice.Repo -and $listingBotChoice.Repo -cne $workspace)){
    throw '等待期间项目绑定已变化，请核对原项目。'
 }
 $listingBotChoice.Repo=$workspace
 return [string]$state.hostMcpWorkspaceKey
}
function Get-ListingProject([string]$Path) {
 $all=(Read-ListingOrca @('repo','list')).repos
 if($null -eq $all){throw '未能读取本机 Orca 项目，请保持 Orca 打开。'}
 $hits=@($all|Where-Object {$_.displayName -in @('电商项目','AI自动上架') -or $_.path -eq $Path -or
    ($_.path -and [IO.Path]::GetFileName(([string]$_.path).TrimEnd('\')) -in @('电商项目','AI自动上架'))})
 if($hits.Count -ne 1 -or $hits[0].path -ne $Path -or $hits[0].kind -ne 'folder' -or !$hits[0].id){
    throw '无法确认唯一的电商项目。请检查是否已有同名目录。'
 }
 if((Select-ListingPath $all) -ne $Path){throw '原目录已变化，请核对原项目。'}
 $w=(Read-ListingOrca @('worktree','show','--worktree',('path:'+$Path))).worktree
 Assert-ListingComplete $w
 if($w.id -isnot [string] -or !$w.id.Trim() -or $w.hostId -isnot [string] -or !$w.hostId.Trim() -or
    $w.isArchived -isnot [bool] -or $w.isArchived -or $w.path -isnot [string] -or $w.path -ne $Path -or
    $w.repoId -isnot [string] -or $w.repoId -cne $hits[0].id -or
    ($listingBotChoice.Worktree -and ($listingBotChoice.Worktree -cne $w.id -or $listingBotChoice.Machine -cne $w.hostId))){
    throw '电商项目路径或状态不匹配。请让公司主负责人核对。'
 }
 $listingBotChoice.Worktree=$w.id
 $listingBotChoice.Machine=$w.hostId
 return [string]$w.repoId
}
function Confirm-ListingBinding([string]$Path,[string]$Bot,[string]$Project) {
 if((Get-ListingBot) -cne $Bot -or (Get-ListingProject $Path) -cne $Project -or
    (Get-ListingBinding) -cne $Project){throw '机器人或绑定项目已改变，请核对原机器人与电商项目的绑定。'}
}
function Enter-ListingBotProject {
 $bot=Get-ListingBot
 $all=(Read-ListingOrca @('repo','list')).repos
 if($null -eq $all){throw '无法核对本机项目。请让公司主负责人检查 Orca。'}
 $key=Get-ListingBinding
 if($key){
    $linked=@($all|Where-Object {$_.id -ceq $key})
    if($linked.Count -ne 1 -or $linked[0].kind -ne 'folder' -or !$linked[0].path -or
       [IO.Path]::GetFileName($linked[0].path) -cnotin @('电商项目','AI自动上架')){
       throw '原机器人绑定的电商项目未能唯一核实。请核对原绑定，不新建项目。'
    }
 }
 if(!$key){if(!$InstallProxy -or $env:LISTING_OFFLINE_SETUP -eq '1'){throw '缺少本次指定安装代理，已暂停。请使用公司提供的安装通道。'}}
 $path=Select-ListingPath $all
 if($key -and (Get-ListingProject $path) -cne $key){throw '原工作区未核实。'}
 Push-Location -LiteralPath $path
 try{
   $item=Get-ListingFolder
   if($item.Path -ne $path){throw '项目位置已变更，已停止安装。'}
   if(!@($all|Where-Object {$_.path -eq $path}).Count){
      $null=Read-ListingOrca @('repo','add','--kind','folder','--path',$path)
   }
   $project=if($key){$key}else{Get-ListingProject $path}
   if($key -and $key -cne $project){throw '等待期间项目标识已变化。请先核对原绑定。'}
   $currentKey=Get-ListingBinding
   if($currentKey -cne $project){
      if($key -or $currentKey){throw '原机器人绑定发生变化，请重新核实，保留原项目。'}
      Write-Host ('电商项目已添加到 Orca，位置为 '+$path)
      Write-Host '等待绑定。设置 → Bots → 选刚核对的原机器人 → 项目 → 绑定项目 → 选择上方项目路径。选好后自动继续。'
      $until=[DateTime]::UtcNow.AddMinutes(15)
      do {
        Start-Sleep -Seconds 8
        $new=Get-ListingBinding
        if($new -ceq $project){break}
        if($new -and $new -cne $key){throw '检测到其他绑定，未访问该项目。请核对选择。'}
        if([DateTime]::UtcNow -ge $until){throw '还没有确认绑定。选好原项目后，在原主聊天重发「第一次安装指令」全文。'}
      }while($true)
   }
   Confirm-ListingBinding $path $bot $project
   $after=Get-ListingFolder
   if($after.Path -cne $item.Path -or $after.Installed -ne $item.Installed -or $after.Pending -cne $item.Pending){throw '绑定核对期间安装记录已变化，已保留现场。'}
   return [pscustomobject]@{Path=$item.Path;Bot=$bot;Project=$project;Pending=$item.Pending;Installed=$item.Installed}
 }finally{Pop-Location}
}
$listingPreviousEncoding=[Console]::OutputEncoding
try {
 [Console]::OutputEncoding=[Text.UTF8Encoding]::new($false)
 $OutputEncoding=[Console]::OutputEncoding
 $boundFolder=Enter-ListingBotProject
 Push-Location -LiteralPath $boundFolder.Path
 try {
 $selectedListing=Get-ListingFolder
 if($selectedListing.Path -ne $boundFolder.Path -or $selectedListing.Pending -cne $boundFolder.Pending -or $selectedListing.Installed -ne $boundFolder.Installed){throw '项目已变化，请核对绑定。'}
 if($selectedListing.Installed -and !$selectedListing.Pending){
    # 只允许本版公开入口绑定的原说明。旧版、链接、缺件一律不执行，也不自动重装或查新。
    Confirm-ListingBinding $selectedListing.Path $boundFolder.Bot $boundFolder.Project
    $entry=Join-Path $selectedListing.Path '中文入口.md'
    $item=Get-Item -LiteralPath $entry -Force -ErrorAction Stop
    if($item.PSIsContainer -or $item.LinkType -or ($item.Attributes -band [IO.FileAttributes]::ReparsePoint) -or
       $item.Length -lt 1 -or $item.Length -gt 1200000){throw '原接入说明待核，已保留原目录。'}
    $raw=[IO.File]::ReadAllBytes($entry)
    $digest=[Security.Cryptography.SHA256]::Create()
    try{$sha=[BitConverter]::ToString($digest.ComputeHash($raw)).Replace('-','').ToLowerInvariant()}
    finally{$digest.Dispose()}
    if($sha -cne 'e777ab11957b5111a90afd75ab8c5f6540e76122647828b40001ea871758920a'){throw '当前说明与已有签发版不同，请从原项目接续，不使用旧版分发指令。'}
    $text=[Text.UTF8Encoding]::new($false,$true).GetString($raw)
    $blocks=[regex]::Matches($text,'(?ms)^~~~powershell\r?\n(.+?)\r?\n~~~\s*$')
    if($blocks.Count -ne 1){throw '原接入说明不完整。'}
    Confirm-ListingBinding $selectedListing.Path $boundFolder.Bot $boundFolder.Project
    $resume=[pscustomobject]@{Folder=$boundFolder;Sequence=72;EntryHash=$sha;LocalResume=$true}
    & ([scriptblock]::Create($blocks[0].Groups[1].Value)) $resume -InstallProxy $InstallProxy
    return
 }
 if(!$InstallProxy -or $env:LISTING_OFFLINE_SETUP -eq '1'){throw '缺少本次指定安装代理，已暂停。请使用公司提供的安装通道。'}
 Write-Host '项目已绑定。正在核对 GitHub。'
 $dir=Join-Path $env:LOCALAPPDATA 'ListingFirstAccess'
 $zipHash='c3614688f33174151507c695fecdcf6cb66455106a6c6bcd765d6b1ef71c2135'
 $appHash='76f889ffbbae5ea459b92e11208bcf1d88a60f915655b5c39100e4033d900cf3'
function Get-ListingFirstProxy {
    $binding = Join-Path $selectedListing.Path '运行'
    $origin = $InstallProxy
    if(!$origin){throw '缺少本次指定安装代理，已在连接 GitHub 前暂停。请使用公司提供的安装通道。'}
    if($env:LISTING_OFFLINE_SETUP -eq '1'){throw '当前只核对本地安装包。'}
    if($env:LISTING_FIRST_INSTALL_ROOT -and $env:LISTING_FIRST_INSTALL_ROOT -cne $binding){throw '本次代理与安装目录不符。'}
    if(
        $origin -cnotmatch '\Ahttp://(127\.0\.0\.1|(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,24}|(?:[0-9]{1,3}\.){3}[0-9]{1,3}):([1-9][0-9]{0,4})\z' -or
        [int]$Matches[2] -gt 65535) { throw '本次安装代理或目录不符。' }
    $name=$Matches[1]
    if ($name.Length -gt 253 -or ([uri]$origin).Host -cne $name -or $name -eq '0.0.0.0') { throw '安装代理地址无效。' }
    if ($name -cmatch '^[0-9.]+$') {
        $ip=[Net.IPAddress]::Parse($name)
        $first=$ip.GetAddressBytes()[0]
        if($ip.ToString() -cne $name -or ($first -ge 224 -and $first -le 239)){throw '安装代理地址无效。'}
    }
    if(Test-Path -LiteralPath $binding -ErrorAction Stop){
        if((Get-Item -LiteralPath $binding -Force -ErrorAction Stop).Attributes -band [IO.FileAttributes]::ReparsePoint){throw '项目目录异常。'}
    }
    foreach($relative in 'sync','sync\_local','sync\local_private','sync\_local\project-routes','sync\local_private\employee-network.bin'){
        $item=Join-Path $binding $relative
        if(Test-Path -LiteralPath $item -ErrorAction Stop){
            if((Get-Item -LiteralPath $item -Force -ErrorAction Stop).Attributes -band [IO.FileAttributes]::ReparsePoint){throw '项目线路目录异常。'}
            if($relative -in @('sync\_local\project-routes','sync\local_private\employee-network.bin')){throw '已有项目线路，请在原项目中接续，不使用临时代理。'}
        }
    }
    if(Test-Path -LiteralPath (Join-Path $binding 'sync\local_private\connection.json') -ErrorAction Stop){
        throw '已绑定原项目，请回原项目接续。首次安装不发起程序更新。'
    }
    return $origin
}
function Save-ListingFirstAsset([uri]$Url,[string]$Stage,[string]$Origin) {
    # 此路径只下载本页锁定的便携工具。每一跳均明确使用同一个代理，禁系统代理与凭据。
    Add-Type -AssemblyName System.Net.Http
    $assets=@('objects.githubusercontent.com','release-assets.githubusercontent.com','github-releases.githubusercontent.com')
    if($Url.Host -cnotin @('nodejs.org','github.com')){throw '下载目标未核准。'}
    $current=$Url
    for($hop=0;$hop -lt 5;$hop++){
        if((Get-ListingFirstProxy) -cne $Origin -or !$current.IsAbsoluteUri -or $current.Scheme -cne 'https' -or
            $current.Port -ne 443 -or $current.UserInfo -or $current.Fragment -or
            $current.OriginalString -match '[\x00-\x20\x7f\\]' -or !$current.AbsolutePath.StartsWith('/') -or
            $current.AbsolutePath.StartsWith('//') -or ($hop -and ($Url.Host -cne 'github.com' -or $current.Host -cnotin $assets))){
            throw '安装线路或下载目标待核。'
        }
        $proxy=[Net.WebProxy]::new([uri]$Origin,$false)
        $proxy.UseDefaultCredentials=$false
        if($proxy.IsBypassed($current) -or $proxy.GetProxy($current) -ne [uri]$Origin){throw '未采用指定安装代理。'}
        $handler=[Net.Http.HttpClientHandler]::new()
        $handler.UseProxy=$true
        $handler.Proxy=$proxy
        $handler.UseDefaultCredentials=$false
        $handler.UseCookies=$false
        $handler.AllowAutoRedirect=$false
        $client=[Net.Http.HttpClient]::new($handler)
        try{
            $client.Timeout=[TimeSpan]::FromSeconds(180)
            $response=$client.GetAsync($current,[Net.Http.HttpCompletionOption]::ResponseHeadersRead).GetAwaiter().GetResult()
            try{
                if([int]$response.StatusCode -in 301,302,303,307,308){
                    $next=$response.Headers.Location
                    if(!$next -or !$next.IsAbsoluteUri){throw '安装附件地址无效。'}
                    $current=$next
                    continue
                }
                $size=$response.Content.Headers.ContentLength
                if([int]$response.StatusCode -ne 200 -or ($null -ne $size -and ($size -le 0 -or $size -gt 536870912))){
                    throw '安装包响应异常。'
                }
                $stream=$response.Content.ReadAsStreamAsync().GetAwaiter().GetResult()
                $timer=[Threading.CancellationTokenSource]::new(180000)
                try{
                    $out=[IO.File]::Open($Stage,[IO.FileMode]::CreateNew,[IO.FileAccess]::Write,[IO.FileShare]::None)
                    try{
                        $buffer=[byte[]]::new(65536)
                        while(($count=$stream.ReadAsync($buffer,0,$buffer.Length,$timer.Token).GetAwaiter().GetResult()) -gt 0){
                            if($out.Length+$count -gt 536870912){throw '安装包过大。'}
                            $out.Write($buffer,0,$count)
                        }
                        if(!$out.Length -or ($null -ne $size -and $out.Length -ne $size)){throw '安装包不完整。'}
                    }finally{$out.Dispose()}
                }finally{$timer.Dispose();$stream.Dispose()}
                if((Get-ListingFirstProxy) -cne $Origin){throw '安装代理有变化。'}
                return
            }finally{$response.Dispose()}
        }finally{$client.Dispose()}
    }
    throw '安装包跳转过多。'
}
function Set-ListingFirstGitHub($Info){
    $origin=Get-ListingFirstProxy
    if(!$origin -or $origin -cne $listingFirstOrigin){throw '本次安装代理发生变化。'}
    $options=$Info.EnvironmentVariables
    foreach($key in @($options.Keys)){
        if($key -match '_PROXY$|^(GH_HOST|GH_DEBUG|GH_TOKEN|GITHUB_TOKEN|GH_ENTERPRISE_TOKEN|GITHUB_ENTERPRISE_TOKEN|GIT_SSL_NO_VERIFY)$'){$options.Remove($key)}
    }
    foreach($key in 'HTTP_PROXY','HTTPS_PROXY','ALL_PROXY'){$options[$key]=$origin}
    $options['NO_PROXY']=''
    $options['GH_NO_UPDATE_NOTIFIER']='1'
    $options['GH_NO_EXTENSION_UPDATE_NOTIFIER']='1'
}
function Save-ListingFirstArchive([uri]$Url,[string]$File,[string]$Digest){
    if(Test-Path -LiteralPath $File){
        if((Get-FileHash -LiteralPath $File -Algorithm SHA256).Hash -ne $Digest){throw '原安装包校验失败，已保留现场。'}
        return
    }
    $stage=$File+'.'+[Guid]::NewGuid().ToString('N')+'.partial'
    try{
        Save-ListingFirstAsset $Url $stage $listingFirstOrigin
        if((Get-FileHash -LiteralPath $stage -Algorithm SHA256).Hash -ne $Digest){throw '安装包摘要不符。'}
        [IO.File]::Move($stage,$File)
    }catch{throw '指定代理或锁定安装包未核实，已暂停安装。'}
    finally{if([IO.File]::Exists($stage)){[IO.File]::Delete($stage)}}
}
$listingFirstOrigin=Get-ListingFirstProxy
 if(!$selectedListing.Installed -or $selectedListing.Pending){Confirm-ListingRecoveryZip $dir $zipHash ([bool]$selectedListing.Pending)}
 $homeGh=Join-Path $dir ('gh-'+$zipHash.Substring(0,12))
 $gh=Join-Path $homeGh 'bin/gh.exe'
 if(!(Test-Path -LiteralPath $gh -PathType Leaf) -or (Get-FileHash -LiteralPath $gh).Hash -ne $appHash){
    [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
    $null=[IO.Directory]::CreateDirectory($dir)
    $zip=Join-Path $dir ($zipHash+'.zip')
    if(!(Test-Path -LiteralPath $zip) -or (Get-FileHash -LiteralPath $zip).Hash -ne $zipHash){
       Save-ListingFirstArchive 'https://github.com/cli/cli/releases/download/v2.107.0/gh_2.107.0_windows_amd64.zip' $zip $zipHash
    }
    if((Get-FileHash -LiteralPath $zip).Hash -ne $zipHash){throw 'GitHub 工具下载不完整。请检查网络后在原主聊天重发安装指令。'}
    if(Test-Path -LiteralPath $homeGh){
       $homeGh=Join-Path $dir ('gh-'+$zipHash.Substring(0,12)+'-'+[guid]::NewGuid().ToString('N'))
       $gh=Join-Path $homeGh 'bin/gh.exe'
       Write-Host '上次安装未完成。原目录已保留，正在使用已核对的官方安装包恢复。'
    }
    Add-Type -AssemblyName System.IO.Compression.FileSystem
    [IO.Compression.ZipFile]::ExtractToDirectory($zip,$homeGh)
 }
 if((Get-FileHash -LiteralPath $gh).Hash -ne $appHash){throw 'GitHub 工具核验未通过，已停止。'}
function Read-ListingInstallQuery([string]$Cli,[string]$Endpoint,[string]$Query) {
    # 只包住两项固定 GET。登录与本人操作保持原通道，读取超时不再串联下一轮。
    $ErrorActionPreference='Stop'
    $stop=[pscustomobject]@{Stopped=$true;Code=-1;Lines=@()}
    # 仅允许安装流程的只读请求。登录与接受邀请仍由本人在 GitHub 办理。
    if($Endpoint -cmatch '\Alist/([1-9][0-9]{2,4})\z'){
        $size=[int]$Matches[1]
        if($size -lt 200 -or $size -gt 10000 -or $Query -cne 'map(.nameWithOwner)'){return $stop}
        $argsText='repo list NDZDY106 --visibility private --limit '+$size+' --json nameWithOwner --jq "map(.nameWithOwner)"'
    }else{
        if($Endpoint -cnotmatch '\A(?:user|user/repository_invitations\?per_page=100(?:&page=[1-5])?|repos/[A-Za-z0-9-]{1,39}/[A-Za-z0-9_.-]{1,100}(?:/git/ref/heads/main|/readme\?ref=[a-f0-9]{40})?)\z' -or !$Query -or $Query -match '["\r\n]'){return $stop}
        $argsText='api --hostname github.com '+$Endpoint+' --jq "'+$Query+'"'
    }
    $proc=[Diagnostics.Process]::new()
    $started=$false
    try{
        $info=$proc.StartInfo
        $info.FileName=$Cli
        $info.Arguments=$argsText
        $info.UseShellExecute=$false
        $info.CreateNoWindow=$true
        $info.EnvironmentVariables['GH_PROMPT_DISABLED']='1'
        Set-ListingFirstGitHub $info
        $info.RedirectStandardInput=$true
        $info.RedirectStandardOutput=$true
        $info.RedirectStandardError=$true
        $info.StandardOutputEncoding=[Text.UTF8Encoding]::new($false,$true)
        $info.StandardErrorEncoding=[Text.UTF8Encoding]::new($false,$true)
        $started=$proc.Start()
        if(!$started){return $stop}
        $proc.StandardInput.Close()
        $out=$proc.StandardOutput.ReadToEndAsync()
        $err=$proc.StandardError.ReadToEndAsync()
        # 分段等待同一个进程，让父管道取消时及时进入 finally。总时限和请求次数不变。
        $clock=[Diagnostics.Stopwatch]::StartNew()
        do{
            $left=18000-[int]$clock.ElapsedMilliseconds
            if($left -le 0){return $stop}
        }until($proc.WaitForExit([Math]::Min(100,$left)))
        if(![Threading.Tasks.Task]::WaitAll([Threading.Tasks.Task[]]@($out,$err),1000)){return $stop}
        $text=$out.Result
        if($proc.ExitCode -ne 0){$text+=' '+$err.Result}
        return [pscustomobject]@{Stopped=$false;Code=$proc.ExitCode;Lines=@(($text -replace '\r?\n\z','') -split '\r?\n')}
    }catch{return $stop}
    finally{
        if($started){try{if(!$proc.HasExited){$proc.Kill();[void]$proc.WaitForExit(1000)}}catch{}}
        $proc.Dispose()
    }
}
 function Read-ListingForInstall([string]$Endpoint,[string]$Query) {
    $read=Read-ListingInstallQuery $gh $Endpoint $Query
    if($read.Stopped){throw 'GitHub 读取未完成。请保留原目录，恢复后重发原安装指令，无需重复申请。'}
    if($read.Code -in @(2,130,-1073741510)){throw '已取消本次 GitHub 核对。请保留原目录。'}
    if($read.Code -and ($read.Lines -join ' ') -match 'HTTP 429\b|rate limit|retry-after'){
       throw 'GitHub 暂时限制了本次读取。请稍后核实原账号，无需重登或申请。'
    }
    if($read.Code -and ($read.Lines -join ' ') -match 'HTTP 403\b'){
       throw 'GitHub 返回 403，无法确认权限。请核对本人登录和公司授权，无需重复申请。'
    }
    return $read
 }
 function Get-LoginForInstall {
    $ErrorActionPreference='Continue'
    for($attempt=1;$attempt -le 3;$attempt++){
       $read=Read-ListingForInstall user '[.id,.login] | @tsv'
       $raw=$read.Lines
       $code=$read.Code
       $lines=@($raw | Where-Object {$_ -is [string]})
       if(!$code -and $lines.Count -eq 1 -and $lines[0] -match '^([1-9][0-9]*)\t([a-zA-Z0-9](?:[a-zA-Z0-9-]{0,37}[a-zA-Z0-9])?)$' -and !$lines[0].Contains('--')){
          return ($Matches[1]+'/'+$Matches[2])
       }
       $message=$raw -join ' '
       if($code -and $message -match 'HTTP (403|429)\b|rate limit'){throw 'GitHub 暂时限制了身份核对。请稍后复查原账号，无需重登或申请。'}
       if($code -and $message -match '\bHTTP 401\b|not logged (in|into)|please run:\s*gh auth login'){return $null}
       if($attempt -lt 3){Start-Sleep -Seconds 2}
    }
    throw 'GitHub 身份暂时无法核实。请检查网络后用原指令继续，无需重登或申请。'
 }
 function Confirm-InstallIdentity([string]$Expected){
    if(!$Expected -or (Get-LoginForInstall) -ne $Expected){throw '登录身份已变化，请用原 GitHub 账号继续。'}
 }
 function Get-InstallHash([byte[]]$bytes){
    $sha=[Security.Cryptography.SHA256]::Create()
    try{return [BitConverter]::ToString($sha.ComputeHash($bytes)).Replace('-','').ToLowerInvariant()}finally{$sha.Dispose()}
 }
 function Test-InstallInvitation([string]$Identity){
    $ErrorActionPreference='Continue'
    $unknown='公司邀请暂时无法核实。请查看本人 GitHub 通知，稍后用原指令复查，不重复申请。'
    $hits=0
    for($page=1;$page -le 5;$page++){
       $uri='user/repository_invitations?per_page=100&page='+$page
       $read=Read-ListingForInstall $uri 'arrays | map([.repository.full_name,.repository.private,.invitee.id,.invitee.login,.inviter.login,.permissions,.expired,.id])'
       if($read.Code){throw $unknown}
       $raw=$read.Lines
       try{$data=ConvertFrom-Json -InputObject ('{"rows":'+($raw -join ' ')+'}') -ErrorAction Stop}catch{throw $unknown}
       if($data.rows -isnot [array] -or $data.rows.Count -gt 100){throw $unknown}
       foreach($row in $data.rows){
          if($row -isnot [array] -or $row.Count -ne 8 -or $row[0] -isnot [string] -or $row[0] -notmatch '^[^/\s]+/[^/\s]+$'){throw $unknown}
          if((Get-InstallHash ([Text.Encoding]::UTF8.GetBytes($row[0].ToLowerInvariant()))) -ne 'd3056be46e2fd05f0aa8d46b300d41ed17cce6f9abee137ae6f6620c406d8ffc'){continue}
          $hits++
          if($hits -gt 1 -or $row[1] -isnot [bool] -or !$row[1] -or
             ([string]$row[2]+'/'+$row[3]) -ne $Identity -or $row[4] -ne $row[0].Split('/')[0] -or
             ($row[2] -isnot [int] -and $row[2] -isnot [long]) -or $row[3] -isnot [string] -or $row[4] -isnot [string] -or
             $row[5] -isnot [string] -or $row[5] -cnotin @('write','push') -or
             ($null -ne $row[6] -and ($row[6] -isnot [bool] -or $row[6])) -or
             ($row[7] -isnot [int] -and $row[7] -isnot [long]) -or [string]$row[7] -notmatch '^[1-9][0-9]{0,18}$'){throw $unknown}
       }
       if($data.rows.Count -lt 100){return ($hits -eq 1)}
    }
    throw $unknown
 }
 function Get-InstallNext($Folder,[string]$Identity){
    if($Identity.Split('/')[1] -eq 'NDZDY106' -or $Folder.Installed -or $Folder.Stage){
       throw '原项目访问未核实。请核对本人原账号和公司读写权限，保留原目录，无需申请入组。'
    }
    $pending=Test-InstallInvitation $Identity
    Confirm-InstallIdentity $Identity
    if($pending){return 'accept'}
    return 'request'
 }
 function Confirm-InstallAccess([string]$Source){
    $ErrorActionPreference='Continue'
    $read=Read-ListingForInstall "repos/$Source" '[.private,.permissions.pull,.permissions.push]'
    $meta=$read.Lines
    if($read.Code){
       $detail=$meta -join ' '
       if($detail -match 'HTTP 429\b|rate limit'){throw 'GitHub 暂时限流，稍后用原指令复查。'}
       if($detail -match 'HTTP 401\b'){throw '登录已失效。请用本人原账号重新登录。'}
       if($detail -match 'HTTP 403\b|HTTP 404\b'){throw '公司项目访问受限。请核实原账号和读写权限，无需重复申请。'}
       throw 'GitHub 访问状态未核实。请检查网络后重试，无需重复申请。'
    }
    $flags=$meta -join [char]10
    if(!($flags -cmatch '\A[ \t\r\n]*\[[ \t\r\n]*true[ \t\r\n]*,[ \t\r\n]*true[ \t\r\n]*,[ \t\r\n]*(true|false)[ \t\r\n]*\][ \t\r\n]*\z')){
       throw '公司私有仓库及读写权限未核实。已停止。'
    }
    if($Matches[1] -ceq 'false'){throw '当前账号只有读取权限。请公司主负责人核对本项目写权限，无需重复申请。'}
 }
 function Find-InstallSource {
    $limit=200
    do{
       $unknown='GitHub 暂时无法核对访问权。请确认网络后重发原指令，无需重复申请。'
       $read=Read-ListingForInstall ("list/"+$limit) 'map(.nameWithOwner)'
       if($read.Code){throw $unknown}
       try{$result=ConvertFrom-Json -InputObject ('{"items":'+($read.Lines -join ' ')+'}') -ErrorAction Stop}catch{throw $unknown}
       $names=$result.items
       if($names -isnot [array] -or $names.Count -gt $limit){throw $unknown}
       $seen=@{}
       foreach($item in $names){
          if($item -isnot [string] -or $item -notmatch '\ANDZDY106/[a-zA-Z0-9_.-]{1,100}\z' -or $seen.ContainsKey($item)){throw $unknown}
          $seen[$item]=$true
       }
       foreach($n in $names){
         if((Get-InstallHash ([Text.Encoding]::UTF8.GetBytes($n.ToLowerInvariant()))) -eq 'd3056be46e2fd05f0aa8d46b300d41ed17cce6f9abee137ae6f6620c406d8ffc'){return $n}
       }
       if($names.Count -lt $limit){return}
       if($limit -eq 10000){break}
       $limit=[Math]::Min(10000,2*$limit)
    }while($limit -le 10000)
    throw '可见项目太多，暂时无法确定公司的安装来源。请让公司主负责人核查。'
 }
 function Confirm-ListingSignedInAccount([string]$Identity) {
    $name=$Identity.Split('/')[1]
    if(!$name){throw '未核实当前登录，请保留原目录重试。'}
    try {
       Add-Type -AssemblyName System.Windows.Forms -ErrorAction Stop
       $prompt="本机 GitHub 已登录 @$name。`n`n员工使用自己的账号，公司主负责人使用公司指定的账号。`n要用这个账号接入电商项目吗？`n`n账号不对请选「否」，联系公司主负责人核对本机登录。"
       $answer=[System.Windows.Forms.MessageBox]::Show($prompt,'电商项目 · 核对已有的 GitHub 登录',
          [System.Windows.Forms.MessageBoxButtons]::YesNo,[System.Windows.Forms.MessageBoxIcon]::Question,
          [System.Windows.Forms.MessageBoxDefaultButton]::Button2)
    } catch {throw '未打开 GitHub 账号核对提示。请在这台电脑的 Orca 原主聊天重发安装指令。'}
    if($answer -ne [System.Windows.Forms.DialogResult]::Yes){
       throw '已停止使用当前登录，未申请或切换账号。请在本机核对 GitHub CLI 登录后，回原主聊天重发第一次安装指令全文。'
    }
    Confirm-InstallIdentity $Identity
 }
 $listingPublicIdentity=Get-LoginForInstall
 if($listingPublicIdentity){Confirm-ListingSignedInAccount $listingPublicIdentity}
 if(!$listingPublicIdentity){
    throw '请先在公司指定线路完成本人 GitHub 官方登录，再接续本次安装。'
 }
 if(!$listingPublicIdentity){throw 'GitHub 身份未确认。'}
 $login=$listingPublicIdentity.Split('/')[1]
 $repo=Find-InstallSource
 if(!$repo){
    $next=Get-InstallNext $selectedListing $listingPublicIdentity
    if($next -eq 'request'){
       # 查邀请时可能刚好获准，复制前再确认一次。
       $repo=Find-InstallSource
       Confirm-InstallIdentity $listingPublicIdentity
    }
 }
 if(!$repo){
    Confirm-ListingBinding $selectedListing.Path $boundFolder.Bot $boundFolder.Project
    Confirm-InstallIdentity $listingPublicIdentity
    if($next -eq 'request'){
    $note="请邀请我加入电商项目。"+[Environment]::NewLine+"GitHub 用户名："+$login
    try{
       Set-Clipboard -Value $note -ErrorAction Stop
       Write-Host '申请已复制。已发过请等待。首次申请请核对第二行用户名，再将两行原样私发给公司主负责人。'
    }catch{
       Write-Host '未能自动复制。已发过请等待。首次申请请核对第二行用户名，再复制下面两行私发给公司主负责人。'
       Write-Host $note
    }
    }else{
       Write-Host '已有本项目邀请，请用申请账号接受，不要重复申请。'
    }
    Write-Host '收到邀请后，请用申请账号在 GitHub 通知或邀请邮件里点 Accept invitation（接受邀请）。程序自动复查约 15 分钟。'
    Write-Host '请在公司指定线路上查看本人 GitHub 通知。'
    $until=[DateTime]::UtcNow.AddMinutes(15)
    $interrupted=$false
    while(!$repo -and [DateTime]::UtcNow -lt $until){
       Start-Sleep -Seconds 10
       try{$currentIdentity=Get-LoginForInstall}catch{
          if($interrupted -or $_.Exception.Message -notlike 'GitHub 身份暂时无法核实。*'){throw}
          Write-Host '正在等待 GitHub 恢复。请保留原账号，不用重发申请。' 
          $interrupted=$true
          continue
       }
       if($currentIdentity -ne $listingPublicIdentity){throw '登录身份已变化，请用原 GitHub 账号继续。'}
       try{
          $repo=Find-InstallSource
          $interrupted=$false
       }catch{
          if($interrupted -or $_.Exception.Message -notlike 'GitHub 暂时无法核对访问权。*'){throw}
          Write-Host '正在等 GitHub 恢复连接。已经发过的申请不用重发。' 
          $interrupted=$true
       }
    }
    if(!$repo -and $interrupted){throw '网络恢复后重发原安装指令，我会重新检查权限。'}
    if(!$repo){throw '尚未确认访问权限。接受邀请后请回原主聊天重发「第一次安装指令」全文，无需重复申请。'}
 }
 Confirm-InstallIdentity $listingPublicIdentity
 Confirm-InstallAccess $repo
 $read=Read-ListingForInstall "repos/$repo/git/ref/heads/main" '.object.sha'
 if($read.Code -or $read.Lines.Count -ne 1 -or $read.Lines[0] -cnotmatch '^[a-f0-9]{40}$'){throw '公司版本尚未核实，已保留原目录。'}
 $listingPublicTip=$read.Lines[0]
 $read=Read-ListingForInstall "repos/$repo/readme?ref=$listingPublicTip" '.content'
 if($read.Code){throw '公司安装说明暂时无法读取。'}
 $b64=$read.Lines
 $bytes=[Convert]::FromBase64String(($b64 -join ''))
 if((Get-InstallHash $bytes) -ne 'e777ab11957b5111a90afd75ab8c5f6540e76122647828b40001ea871758920a'){throw '公司版本有变化，请从 GitHub 重新读取最新安装说明再继续。'}
 $instructions=[Text.Encoding]::UTF8.GetString($bytes)
 $match=[regex]::Matches($instructions,'(?ms)^~~~powershell\r?\n(.+?)\r?\n~~~\s*$')
 if($match.Count -ne 1){throw '公司安装指令不完整，请联系公司主负责人。'}
 Confirm-InstallIdentity $listingPublicIdentity
 Confirm-ListingBinding $selectedListing.Path $boundFolder.Bot $boundFolder.Project
 & ([scriptblock]::Create($match[0].Groups[1].Value)) ([pscustomobject]@{Identity=$listingPublicIdentity;Folder=$boundFolder;Commit=$listingPublicTip;Sequence=72;EntryHash='e777ab11957b5111a90afd75ab8c5f6540e76122647828b40001ea871758920a'}) -InstallProxy $listingFirstOrigin
 }finally{Pop-Location}
}finally{[Console]::OutputEncoding=$listingPreviousEncoding}
}finally{[Environment]::SetEnvironmentVariable('PSModulePath',$listingModules,'Process')}
}
~~~
