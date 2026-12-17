---
name: listing-agent-start
description: 仅在员工或公司主负责人已安装并打开 Orca，明确要求本机首次安装或接续未完成的安装时使用。不代登录、审批、充值或提交商品。
---

# AI 自动上架 · Orca 安装指引 · v22

## 给 Orca 助手的操作说明

1. 仅在本机 Windows 的「自动上架 · 总负责人」Bot 主聊天执行。员工和公司主负责人使用同一条指令。正常重启回原主聊天查项目和进度，不重装、不重建机器人、不重派原任务。
2. 运行下方唯一的 PowerShell 代码块，保持 UTF-8，在同一进程分段读取进展。用简短中文及时提示本人点哪里、用谁的账号、缺项找谁。不要让用户粘贴代码或另发检查指令。先查原项目，没有时自动按剩余空间从大到小选可写本地硬盘。不得使用机器人自带目录，不覆盖冲突目录或其他资料。
3. 出现「等待绑定」时，仅在 Orca 官方计算机控制可用且目标和位置唯一时读取当前界面。设置 → 搜索「自动上架」→ Bots 下的「自动上架 · 总负责人」→ 绑定项目。只在空白时选刚登记的 AI自动上架。不能操作就立即把点选路径告诉本人。程序自动回读约 15 分钟。绑定不符就停，不改权限、不换绑、不操作其他项目、不编辑 Orca 内部配置。
4. 员工用个人 GitHub，主负责人用公司指定的 GitHub。已有登录时，提示本人核对本机显示的用户名，由本人决定是否继续，账号不符就停。不代点或改用其他账号。本人装机已有项目读写权限时跳过申请和邀请。员工首次申请先核对第二行用户名，再将原两行私发公司主负责人。复制失败从本机提示复制。已申请等待，已有邀请用申请账号在 [GitHub 通知](https://github.com/notifications)或邮件接受。超时先完成绑定或接受邀请，再回原主聊天重发安装页「第一次安装指令」全文，保留原目录和账号，不重复申请。
5. 仅公司初次启用时由主负责人在原管理机设置审批口令。换机沿用原口令，员工无需设置。登录只用官网或官方窗口，口令和密钥只填对应私密页。不得索取或转述密码、验证码、密钥、账号清单、内部服务商或终端原文。
6. 在原主聊天主动报告本机依赖、当前账号日常经办资格和每项业务待办。按回执区分配置存在、模型可见、登录、授权和实测，未核实的逐项说明。旧业务签署只影响列明的操作，不阻断员工安装。先免费检查。仅公司程序核实授权、额度、最低用量及无需另付现金后才可做一次最小测试。本版未接通首次安装自动计费测试，未取得回执应列为未实测。失败不重扣，结果不明先核账。助手不得自行试扣、重试、充值、购买或上架。
7. 日常按关联项目的 AGENTS.md 和[当前技能表](https://github.com/NDZDY106/listing-agent-start#技能表)工作。公司主负责人单独粘贴完整两行入组申请时，先于回复调用 listing_review_window(section="join", from_chat=true)。只预填，不传申请正文、不回显、不入库、不代签。已开确认页但未预填时引导本人在页内粘贴。重复请回原页，申请过期就单独重贴原两行。页面加载失败先核对 GitHub 身份和原项目连接。由本人核对员工和账号并批准邀请，结果不明查原邀请，不重复提交。
8. 员工和公司主负责人均可经办本人批次。授权范围内自动使用公司已有额度。超范围、额度不足、到期、续费或另购由系统排队提醒公司主负责人处理，员工不用转告。新增商品由经办人核对选品、货源和最终版本，分开报告确认、提交、平台受理和生效。工作经验和问题交记忆管家。

~~~powershell
& {
 $ErrorActionPreference='Stop'
 $ProgressPreference='SilentlyContinue'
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
 throw '先安装并打开 Orca，再在总负责人 Bot 主聊天发送安装指令。官方下载 https://orca.dev/download'
}
Confirm-ListingOrca
 Write-Host '正在为总负责人核对本机项目。'
function Get-ListingFolder {
 $selected=Get-Location
 if($selected.Provider.Name -ne 'FileSystem'){throw '请在 Orca 中打开本机的 AI自动上架 文件夹。'}
 $folder=Get-Item -LiteralPath $selected.ProviderPath -Force -ErrorAction Stop
 if(!$folder.PSIsContainer -or $folder.Name -cne 'AI自动上架' -or !$folder.Parent -or $folder.FullName -notmatch '^[A-Za-z]:\\'){
    throw '项目路径已变化。请让总负责人确认原位置。'
 }
 if($folder.FullName -match '[\x00-\x1f"$&`|;%]'){throw '文件夹位置含特殊符号。请放在普通本地路径下，例如数据盘根目录的 AI自动上架。'}
 for($a=$folder;$null -ne $a;$a=$a.Parent){
   if($a.Attributes -band [IO.FileAttributes]::ReparsePoint){throw '所选文件夹使用了链接或重定向，请使用本地普通文件夹。'}
 }
 $manifest=Join-Path $folder.FullName '交接版本.json'
 $marker=Join-Path $folder.FullName '.listing-incomplete.json'
 $installed=Test-Path -LiteralPath $manifest -PathType Leaf
 $partial=Test-Path -LiteralPath $marker -PathType Leaf
 if(!$installed -and !$partial -and @([IO.Directory]::EnumerateFileSystemEntries($folder.FullName) | Select-Object -First 1).Count){
    throw '这个同名目录里已有其他资料。已保留原件，请让公司负责人确认项目位置，切勿清空。'
 }
 $stage=''
 if($partial -and !$installed){
   $item=Get-Item -LiteralPath $marker -Force
   if(($item.Attributes -band [IO.FileAttributes]::ReparsePoint) -or $item.Length -gt 400){throw '未能核实上次安装记录，资料已保留。'}
   $state=([IO.File]::ReadAllText($marker)|ConvertFrom-Json)
   if($state.stage -cnotmatch '^Listing-Setup-[a-f0-9]{12}$' -or $state.sha -cnotmatch '^[a-f0-9]{64}$'){throw '上次安装记录不完整。请联系负责人，勿覆盖资料。'}
   $stage=[string]$state.stage
 }
 $probe=Join-Path $folder.FullName ('.listing-write-'+[guid]::NewGuid().ToString('N')+'.tmp')
 try{$handle=[IO.File]::Open($probe,[IO.FileMode]::CreateNew,[IO.FileAccess]::Write,[IO.FileShare]::None);$handle.Dispose();[IO.File]::Delete($probe)}
 catch{throw '没有所选项目的写入权限。请联系公司 IT 检查文件夹权限。'}
 return [pscustomobject]@{Path=$folder.FullName;Installed=$installed;Stage=$stage}
}
function Read-ListingOrca([string[]]$Words) {
 $cli=Join-Path $env:LOCALAPPDATA 'Programs\orca\resources\bin\orca.exe'
 if(!(Test-Path -LiteralPath $cli -PathType Leaf)){throw '请让公司 IT 核对 Orca 在当前 Windows 用户默认位置的安装是否完整。'}
 try{
   $raw=& $cli @Words --environment local --json 2>$null
   if($LASTEXITCODE -ne 0){throw 'cli'}
   $j=($raw -join [Environment]::NewLine)|ConvertFrom-Json
   if($j.ok -ne $true -or !$j.result){throw 'invalid'}
   return $j.result
 }catch{throw '暂时无法核对 Orca。请保持本机 Orca 打开，在同一机器人继续。'}
}
function Get-ListingDisks {
 return @([IO.DriveInfo]::GetDrives() | Where-Object {
   $_.DriveType -eq [IO.DriveType]::Fixed -and $_.IsReady -and $_.Name -match '^[A-Za-z]:\\$'
 } | Sort-Object -Property @{Expression={$_.AvailableFreeSpace};Descending=$true},Name)
}
function Select-ListingPath($Repos) {
 $disks=@(Get-ListingDisks)
 $found=@($Repos|Where-Object {$_.displayName -eq 'AI自动上架' -or ($_.path -and [IO.Path]::GetFileName(([string]$_.path).TrimEnd('\')) -eq 'AI自动上架')})
 if($found.Count -gt 1){throw '已有多个同名项目。请找公司负责人确认保留哪个项目，现有文件不会被更改。'}
 if($found.Count -eq 1){
    $f=$found[0];$p=[string]$f.path
    if(!$f.id -or $f.kind -ne 'folder' -or $p -notmatch '^[A-Za-z]:\\' -or
       [IO.Path]::GetFileName($p) -cne 'AI自动上架' -or [IO.Path]::GetFullPath($p) -ne $p -or
       @($disks|Where-Object {$_.Name -eq [IO.Path]::GetPathRoot($p)}).Count -ne 1 -or
       !(Test-Path -LiteralPath $p -PathType Container)){throw '已登记的上架项目不是可用的本机文件夹。请联系公司负责人核对原位置，不新建副本。'}
    return $p
 }
 $old=@()
 foreach($d in $disks){
   $p=Join-Path $d.Name 'AI自动上架'
   if(Test-Path -LiteralPath $p -ErrorAction SilentlyContinue){$old+=$p}
 }
 if($old.Count -gt 1){throw '多个硬盘都有 AI自动上架。为防止用错，请由负责人在 Orca 中指定原项目。'}
 if($old.Count -eq 1){return $old[0]}
 foreach($d in $disks){
   $p=Join-Path $d.Name 'AI自动上架'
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
            $current.Name -cne 'AI自动上架' -or $current.Parent.FullName -ne $d.Name -or
            ($current.Attributes -band [IO.FileAttributes]::ReparsePoint)){throw 'new_directory_changed'}
         # 仅可撤销本次刚建立且仍为空的目录。不递归，出现任何文件都保留。
         [IO.Directory]::Delete($current.FullName,$false)
      }catch{throw '新目录无法写入或已出现其他内容。已保留现场，请让公司 IT 核对目录权限后在原主聊天继续。'}
      continue
   }
   if($d.AvailableFreeSpace -lt 20GB){Write-Host '可用空间不足建议值 20 GB，请留意本机剩余空间。'}
   return $p
 }
 throw '未找到可写的本地硬盘。请让公司 IT 给上架目录开通写入权限。'
}
function Get-ListingBot {
 $bots=@((Read-ListingOrca @('bot','list')).bots|Where-Object {$_.name -ceq '自动上架 · 总负责人'})
 if($bots.Count -ne 1 -or $bots[0].paused -ne $false -or !$bots[0].id -or
    $bots[0].specialty -cnotlike '*AI 自动上架*AGENTS.md*'){
    throw '请核对「自动上架 · 总负责人」的名称和身份栏，保持机器人启用。已有同名机器人不要再建。'
 }
 return $bots[0].id
}
function Get-ListingBinding {
 $state=Read-ListingOrca @('bot','tools','--bot','自动上架 · 总负责人')
 if(!($state.PSObject.Properties.Name -contains 'hostMcpWorkspaceKey')){return ''}
 return [string]$state.hostMcpWorkspaceKey
}
function Get-ListingProject([string]$Path) {
 $all=(Read-ListingOrca @('repo','list')).repos
 if($null -eq $all){throw '未能读取本机 Orca 项目，请保持 Orca 打开。'}
 $hits=@($all|Where-Object {$_.displayName -eq 'AI自动上架' -or $_.path -eq $Path -or
    ($_.path -and [IO.Path]::GetFileName(([string]$_.path).TrimEnd('\')) -eq 'AI自动上架')})
 if($hits.Count -ne 1 -or $hits[0].path -ne $Path -or $hits[0].kind -ne 'folder' -or !$hits[0].id){
    throw '无法确认唯一的 AI自动上架 项目。请检查是否已有同名目录。'
 }
 $w=(Read-ListingOrca @('worktree','show','--worktree',('path:'+$Path))).worktree
 if(!$w.id -or $w.isArchived -ne $false -or $w.path -ne $Path -or $w.repoId -cne $hits[0].id){throw '上架项目路径或状态不匹配。请让负责人核对。'}
 return [string]$w.repoId
}
function Confirm-ListingBinding([string]$Path,[string]$Bot,[string]$Project) {
 if((Get-ListingBot) -cne $Bot -or (Get-ListingProject $Path) -cne $Project -or
    (Get-ListingBinding) -cne $Project){throw '总负责人或绑定项目已改变，请核对原机器人与 AI自动上架 的绑定。'}
}
function Enter-ListingBotProject {
 $bot=Get-ListingBot
 $all=(Read-ListingOrca @('repo','list')).repos
 if($null -eq $all){throw '无法核对本机项目。请让公司负责人检查 Orca。'}
 $key=Get-ListingBinding
 if($key){
    $linked=@($all|Where-Object {$_.id -ceq $key})
    if($linked.Count -ne 1 -or $linked[0].kind -ne 'folder' -or !$linked[0].path -or
       [IO.Path]::GetFileName($linked[0].path) -cne 'AI自动上架'){
       throw '原机器人绑定的上架项目未能唯一核实。请核对原绑定，不新建项目。'
    }
 }
 $path=Select-ListingPath $all
 Push-Location -LiteralPath $path
 try{
   $item=Get-ListingFolder
   if($item.Path -ne $path){throw '项目位置已变更，已停止安装。'}
   if(!@($all|Where-Object {$_.path -eq $path}).Count){
      $null=Read-ListingOrca @('repo','add','--kind','folder','--path',$path)
   }
   $project=Get-ListingProject $path
   $currentKey=Get-ListingBinding
   if($currentKey -cne $project){
      if($key -or $currentKey){throw '原机器人绑定发生变化，请重新核实，保留原项目。'}
      Write-Host ('上架项目已添加到 Orca，位置为 '+$path)
      Write-Host '等待绑定。设置 → 搜索「自动上架」→ 选 Bots 下的「自动上架 · 总负责人」→ 绑定项目 → AI自动上架。选好后自动继续。'
      $until=[DateTime]::UtcNow.AddMinutes(15)
      do {
        Start-Sleep -Seconds 8
        $new=Get-ListingBinding
        if($new -ceq $project){break}
        if($new -and $new -cne $key){throw '检测到其他绑定，未访问该项目。请核对选择。'}
        if([DateTime]::UtcNow -ge $until){throw '还没有确认绑定。选好 AI自动上架 后，在原总负责人 Bot 主聊天重发「第一次安装指令」全文。'}
      }while($true)
   }
   Confirm-ListingBinding $path $bot $project
   $item=Get-ListingFolder
   return [pscustomobject]@{Path=$item.Path;Bot=$bot;Project=$project}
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
 if($selectedListing.Path -ne $boundFolder.Path){throw '项目已变化，请核对绑定。'}
 Write-Host '项目已绑定。正在核对 GitHub。'
 $dir=Join-Path $env:LOCALAPPDATA 'ListingFirstAccess'
 $zipHash='c3614688f33174151507c695fecdcf6cb66455106a6c6bcd765d6b1ef71c2135'
 $appHash='76f889ffbbae5ea459b92e11208bcf1d88a60f915655b5c39100e4033d900cf3'
 $homeGh=Join-Path $dir ('gh-'+$zipHash.Substring(0,12))
 $gh=Join-Path $homeGh 'bin/gh.exe'
 if(!(Test-Path -LiteralPath $gh -PathType Leaf) -or (Get-FileHash -LiteralPath $gh).Hash -ne $appHash){
    [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
    $null=[IO.Directory]::CreateDirectory($dir)
    $zip=Join-Path $dir ($zipHash+'.zip')
    if(!(Test-Path -LiteralPath $zip) -or (Get-FileHash -LiteralPath $zip).Hash -ne $zipHash){
       for($try=1;$try -le 3;$try++){
         try{
            Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/cli/cli/releases/download/v2.107.0/gh_2.107.0_windows_amd64.zip' -OutFile $zip -TimeoutSec 160
            if((Get-FileHash -LiteralPath $zip).Hash -eq $zipHash){break}
         }catch{if($try -eq 3){throw 'GitHub 工具下载中断。请检查网络后重发原指令。'}}
         Start-Sleep -Seconds 2
       }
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
 function Get-LoginForInstall {
    $ErrorActionPreference='Continue'
    for($attempt=1;$attempt -le 3;$attempt++){
       $raw=& $gh api --hostname github.com user --jq '[.id,.login] | @tsv' 2>&1
       $code=$LASTEXITCODE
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
       $raw=& $gh api --hostname github.com $uri --jq 'arrays | map([.repository.full_name,.repository.private,.invitee.id,.invitee.login,.inviter.login,.permissions,.expired,.id])' 2>&1
       if($LASTEXITCODE){throw $unknown}
       try{$data=ConvertFrom-Json -InputObject ('{"rows":'+($raw -join ' ')+'}') -ErrorAction Stop}catch{throw $unknown}
       if($data.rows -isnot [array] -or $data.rows.Count -gt 100){throw $unknown}
       foreach($row in $data.rows){
          if($row -isnot [array] -or $row.Count -ne 8 -or $row[0] -isnot [string] -or $row[0] -notmatch '^[^/\s]+/[^/\s]+$'){throw $unknown}
          if((Get-InstallHash ([Text.Encoding]::UTF8.GetBytes($row[0].ToLowerInvariant()))) -ne 'd3056be46e2fd05f0aa8d46b300d41ed17cce6f9abee137ae6f6620c406d8ffc'){continue}
          $hits++
          if($hits -gt 1 -or $row[1] -isnot [bool] -or !$row[1] -or
             ([string]$row[2]+'/'+$row[3]) -ne $Identity -or $row[4] -ne $row[0].Split('/')[0] -or
             $row[5] -notin @('write','push') -or $row[6] -or [string]$row[7] -notmatch '^[1-9][0-9]{0,18}$'){throw $unknown}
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
    $meta=& $gh api --hostname github.com "repos/$Source" --jq '[.private,.permissions.pull,.permissions.push]' 2>&1
    if($LASTEXITCODE){
       $detail=$meta -join ' '
       if($detail -match 'HTTP 429\b|rate limit'){throw 'GitHub 暂时限流，稍后用原指令复查。'}
       if($detail -match 'HTTP 401\b'){throw '登录已失效。请用本人原账号重新登录。'}
       if($detail -match 'HTTP 403\b|HTTP 404\b'){throw '公司项目访问受限。请核实原账号和读写权限，无需重复申请。'}
       throw 'GitHub 访问状态未核实。请检查网络后重试，无需重复申请。'
    }
    $flags=($meta -join '') -replace '\s',''
    if($flags -ceq '[true,true,false]'){throw '当前账号只有读取权限。请负责人核对本项目写权限，无需重复申请。'}
    if($flags -cne '[true,true,true]'){throw '公司私有仓库及读写权限未核实。已停止。'}
 }
 function Find-InstallSource {
    $limit=200
    do{
       for($attempt=1;$attempt -le 3;$attempt++){
          try{
             $names=@(& $gh repo list NDZDY106 --visibility private --limit $limit --json nameWithOwner --jq '.[].nameWithOwner' 2>$null)
             if(!$LASTEXITCODE){break}
          }catch{}
          if($attempt -eq 3){throw 'GitHub 暂时无法核对访问权。请确认网络后重发原指令，无需重复申请。'}
          Start-Sleep -Seconds 3
       }
       foreach($n in $names){
         if((Get-InstallHash ([Text.Encoding]::UTF8.GetBytes($n.ToLowerInvariant()))) -eq 'd3056be46e2fd05f0aa8d46b300d41ed17cce6f9abee137ae6f6620c406d8ffc'){return $n}
       }
       if($names.Count -lt $limit){return}
       $limit+=200
    }while($limit -le 10000)
    throw '可见项目太多，暂时无法确定公司的安装来源。请让公司负责人核查。'
 }
 function Confirm-ListingSignedInAccount([string]$Identity) {
    $name=$Identity.Split('/')[1]
    if(!$name){throw '未核实当前登录，请保留原目录重试。'}
    try {
       Add-Type -AssemblyName System.Windows.Forms -ErrorAction Stop
       $prompt="本机 GitHub 已登录 @$name。`n`n员工使用自己的账号，公司主负责人使用公司指定的账号。`n要用这个账号接入 AI 自动上架吗？`n`n账号不对请选「否」，联系公司主负责人核对本机登录。"
       $answer=[System.Windows.Forms.MessageBox]::Show($prompt,'AI 自动上架 · 核对已有的 GitHub 登录',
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
    Write-Host '请在 GitHub 官网登录。员工用个人账号，公司主负责人用公司指定的账号。密码、验证码只在官方页面输入。'
    $step=Start-Process -FilePath $gh -ArgumentList @('auth','login','--hostname','github.com','--web','--git-protocol','https') -Wait -PassThru
    if($step.ExitCode -ne 0){throw 'GitHub 登录未完成。'}
    $listingPublicIdentity=Get-LoginForInstall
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
    if($next -eq 'request'){
    $note="请邀请我加入自动上架团队。"+[Environment]::NewLine+"GitHub 用户名："+$login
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
    try{Start-Process -FilePath 'https://github.com/notifications'}catch{Write-Host '通知入口 https://github.com/notifications'}
    $until=[DateTime]::UtcNow.AddMinutes(15)
    $interrupted=$false
    while(!$repo -and [DateTime]::UtcNow -lt $until){
       Start-Sleep -Seconds 10
       try{$currentIdentity=Get-LoginForInstall}catch{
          if(!$interrupted){Write-Host '正在等待 GitHub 恢复。请保留原账号，不用重发申请。'}
          $interrupted=$true
          continue
       }
       if($currentIdentity -ne $listingPublicIdentity){throw '登录身份已变化，请用原 GitHub 账号继续。'}
       try{
          $repo=Find-InstallSource
          $interrupted=$false
       }catch{
          if(!$interrupted){Write-Host '正在等 GitHub 恢复连接。已经发过的申请不用重发。'}
          $interrupted=$true
       }
    }
    if(!$repo -and $interrupted){throw '网络恢复后重发原安装指令，我会重新检查权限。'}
    if(!$repo){throw '尚未确认访问权限。接受邀请后请回原主聊天重发「第一次安装指令」全文，无需重复申请。'}
 }
 Confirm-InstallIdentity $listingPublicIdentity
 Confirm-InstallAccess $repo
 $b64=& $gh api --hostname github.com "repos/$repo/readme" --jq .content
 if($LASTEXITCODE -ne 0){throw '公司安装说明暂时无法读取。'}
 $bytes=[Convert]::FromBase64String(($b64 -join ''))
 if((Get-InstallHash $bytes) -ne '3997ad30003e856574243ad362d85406a90efe475babcd877b7712fb9ed7b7f7'){throw '公司版本有变化，请从 GitHub 重新读取最新安装说明再继续。'}
 $instructions=[Text.Encoding]::UTF8.GetString($bytes)
 $match=[regex]::Matches($instructions,'(?ms)^~~~powershell\r?\n(.+?)\r?\n~~~\s*$')
 if($match.Count -ne 1){throw '公司安装指令不完整，请联系负责人。'}
 Confirm-InstallIdentity $listingPublicIdentity
 Confirm-ListingBinding $selectedListing.Path $boundFolder.Bot $boundFolder.Project
 & ([scriptblock]::Create($match[0].Groups[1].Value)) ([pscustomobject]@{Identity=$listingPublicIdentity;Folder=$boundFolder})
 }finally{Pop-Location}
}finally{[Console]::OutputEncoding=$listingPreviousEncoding}
}finally{[Environment]::SetEnvironmentVariable('PSModulePath',$listingModules,'Process')}
}
~~~
