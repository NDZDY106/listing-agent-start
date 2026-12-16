---
name: listing-agent-start
description: 仅在员工已安装并打开 Orca、明确要求在本机安装或重新接手 AI 自动上架时使用。禁止代为审批、登录、付费或上架。
---

# AI 自动上架 · Orca 安装指引 · v17

## 给 Orca 助手的操作说明

1. 只在员工已打开的 Orca 本机 Windows 项目「AI自动上架」执行。用户自选本地盘，首次是同名空文件夹，接续用原项目。不要另建同名目录或改用其他盘、WSL、云主机。首次须有可用模型。
2. 从所在项目根目录运行下方唯一一段 PowerShell，保持 UTF-8。全程一次安装，等待返回，进度分步告知。不要让用户自己敲代码、重复下载安装或再发检查口令。不要索取密码、验证码、口令、密钥、客户数据或导入私人浏览器登录信息。
3. GitHub 使用员工本人账号。先核对已有登录，无需提前配置 Orca 集成或任务来源。已获公司读写权限则自动继续。没权限时提示员工把自动复制的两行申请私发给公司负责人。负责人审核同意后，员工用申请时的账号点击邮件或 [GitHub 通知](https://github.com/notifications)里的「接受邀请」。超时后仅需在原项目继续。账号不同、写权限不全时不要宣告成功。
4. 自动核验工具、公司版本和负责人连接。返回待办只提示下一步和找谁。不得将待确认说成安装失败，也不能略过待办报可用。业务账号及助手由公司提供，按公司选择，不默认指定厂商。
5. 提示建立总负责人时，只建一个。在 [建立总负责人](https://github.com/NDZDY106/listing-agent-start#建立总负责人) 复制名称、身份和项目。电脑选本地 Windows，绑定本项目。完全访问由本人在受信任的公司专用环境为此机器人设置，说明影响，不更改全局权限、不替用户确认。创建后自动核对，已有机器人直接复用。不得代发消息、代批规则、产生费用或上架。
6. 按 [当前技能表](https://github.com/NDZDY106/listing-agent-start#技能表) 使用 ljh 编号。服务商、内部地址、凭据、授权名单不得向未获授权者展示。日常工作中的复用经验、纠正与故障由总负责人和岗位主动交管家，员工无需说固定口令。

~~~powershell
& {
 $ErrorActionPreference='Stop'
 $ProgressPreference='SilentlyContinue'
 if($env:GH_TOKEN -or $env:GITHUB_TOKEN -or ($env:GH_HOST -and $env:GH_HOST -ne 'github.com')){throw '当前终端使用了其他账号配置。请改用本人的普通 Windows 登录环境，不要复制令牌。'}
 [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
function Confirm-ListingWindows {
 if($env:OS -ne 'Windows_NT' -or -not [Environment]::Is64BitOperatingSystem){throw '本套工具需要 Windows 10 或 11 的 64 位系统和 x64 处理器。请在「设置 → 系统 → 关于」检查系统类型。'}
 if($PSVersionTable.PSVersion -lt [version]'5.1'){throw '系统脚本环境版本过低，请由公司 IT 检查 Windows PowerShell 5.1。'}
 try{$build=[int](Get-ItemPropertyValue -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -Name CurrentBuildNumber -ErrorAction Stop)}
 catch{throw '未能核实 Windows 版本，请联系公司 IT。尚未开始安装。'}
 if($build -lt 10240){throw '请使用 Windows 10 或 11 的 x64 电脑。Windows 7、8 和 8.1 不适用。'}
 if(($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') -or ($env:PROCESSOR_ARCHITEW6432 -eq 'ARM64')){Write-Warning '请核对系统类型。本套工具要求 x64 处理器。'}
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
 $apps=Get-Process -Name 'Orca' -ErrorAction SilentlyContinue
 foreach($p in $apps){
   try{
     if($p.SessionId -ne $session -or !$p.Path){continue}
     $folder=Split-Path -Parent $p.Path
     if((Test-Path -LiteralPath (Join-Path $folder 'resources\bin\orca.exe') -PathType Leaf) -and (Test-Path -LiteralPath $p.Path -PathType Leaf)){return}
   }catch{continue}
 }
 throw '先安装并打开 Orca，再在 Orca 本机助手中发送安装指令。官方下载 https://orca.dev/download'
}
Confirm-ListingOrca
 Write-Host '已确认 Orca 正在运行。现在安装接入工具，随后按提示登录 GitHub。'
function Get-ListingFolder {
 $selected=Get-Location
 if($selected.Provider.Name -ne 'FileSystem'){throw '请在 Orca 中打开本机的 AI自动上架 文件夹。'}
 $folder=Get-Item -LiteralPath $selected.ProviderPath -Force -ErrorAction Stop
 if(!$folder.PSIsContainer -or $folder.Name -cne 'AI自动上架' -or !$folder.Parent -or $folder.FullName -notmatch '^[A-Za-z]:\\'){
    throw '请在空间充足的本地磁盘建一个名叫 AI自动上架 的文件夹，在 Orca 添加并打开它，再在这个项目内发送安装指令。'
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
    throw '这个文件夹里已有其他资料。已保留原件，请打开一个空的 AI自动上架 文件夹，或回到此前安装成功的项目。'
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
$selectedListing=Get-ListingFolder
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
    if((Get-FileHash -LiteralPath $zip).Hash -ne $zipHash){throw 'GitHub 工具下载不完整。请检查网络后重新接手。'}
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
    try{$login=& $gh api --hostname github.com user --jq .login 2>$null}catch{return $null}
    if($LASTEXITCODE -eq 0 -and $login -match '^[a-zA-Z0-9][a-zA-Z0-9-]{0,38}$'){return $login}
 }
 function Get-InstallHash([byte[]]$bytes){
    $sha=[Security.Cryptography.SHA256]::Create()
    try{return [BitConverter]::ToString($sha.ComputeHash($bytes)).Replace('-','').ToLowerInvariant()}finally{$sha.Dispose()}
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
 $login=Get-LoginForInstall
 if(!$login){
    Write-Host '请在 GitHub 官网登录你自己的账号。密码、验证码只在官方页面输入。'
    $step=Start-Process -FilePath $gh -ArgumentList @('auth','login','--hostname','github.com','--web','--git-protocol','https') -Wait -PassThru
    if($step.ExitCode -ne 0){throw 'GitHub 登录未完成。'}
    $login=Get-LoginForInstall
 }
 if(!$login){throw 'GitHub 身份未确认。'}
 $repo=Find-InstallSource
 if(!$repo){
    $note="请邀请我加入自动上架团队。"+[Environment]::NewLine+"GitHub 用户名："+$login
    try{
       Set-Clipboard -Value $note -ErrorAction Stop
       Write-Host '申请已复制。请粘贴到公司私聊发给负责人。'
    }catch{
       Write-Host '未能自动复制。请把下面两行复制到公司私聊发给负责人。'
       Write-Host $note
    }
    Write-Host '等负责人同意后，请用同一账号在 GitHub 通知或邀请邮件里点 Accept invitation。我会自动复查约 15 分钟。'
    try{Start-Process -FilePath 'https://github.com/notifications'}catch{Write-Host '通知入口 https://github.com/notifications'}
    $until=[DateTime]::UtcNow.AddMinutes(15)
    $interrupted=$false
    while(!$repo -and [DateTime]::UtcNow -lt $until){
       Start-Sleep -Seconds 10
       try{
          $repo=Find-InstallSource
          $interrupted=$false
       }catch{
          if(!$interrupted){Write-Host '正在等 GitHub 恢复连接。已经发过的申请不用重发。'}
          $interrupted=$true
       }
    }
    if(!$repo -and $interrupted){throw '网络恢复后重发原安装指令，我会重新检查权限。'}
    if(!$repo){throw '还未收到访问权。接受邀请后请重新发一次安装指令。'}
 }
 if((Get-LoginForInstall) -ne $login){throw '登录身份已变化，请用申请时的账号重新接手。'}
 $meta=& $gh api --hostname github.com "repos/$repo" --jq '[.private,.permissions.pull,.permissions.push]'
 if($LASTEXITCODE -ne 0 -or (($meta -join '') -replace '\s','') -ne '[true,true,true]'){throw '仓库读写权限未确认，请负责人核对权限。'}
 $b64=& $gh api --hostname github.com "repos/$repo/readme" --jq .content
 if($LASTEXITCODE -ne 0){throw '公司安装说明暂时无法读取。'}
 $bytes=[Convert]::FromBase64String(($b64 -join ''))
 if((Get-InstallHash $bytes) -ne 'd1c426210c77c70e7e7f0a3d2994eb171b487b20d84efcae96d8e342c777de96'){throw '公司版本有变化，请从 GitHub 重新读取最新安装说明再继续。'}
 $instructions=[Text.Encoding]::UTF8.GetString($bytes)
 $match=[regex]::Matches($instructions,'(?ms)^~~~powershell\r?\n(.+?)\r?\n~~~\s*$')
 if($match.Count -ne 1){throw '公司安装指令不完整，请联系负责人。'}
 if((Get-LoginForInstall) -ne $login){throw '登录身份已改变。'}
 & ([scriptblock]::Create($match[0].Groups[1].Value))
}
~~~
