---
name: listing-agent-start
description: 在 Windows 上首次安装、重新接手或更新公司 AI 自动上架。仅用于用户明确要求接入该项目时。查商品、审批、扣费和上架不要调用此安装技能。
---

# 安装 AI 自动上架 · v15

先确认用户明确要求安装或更新。在操作前，先说明将验证 GitHub 身份、按需安装官方工具并读取公司私库。GitHub 用本人账号，其他服务由公司提供。只指导本人在官网登录，不索要密码、验证码、访问令牌或审批口令。全程不要切换其他项目的账号，不覆盖已有同名目录。

## 怎样执行

- 仅适用于 Windows 10/11 x64 和有本机执行权限的助手。无本机权限时说明使用[新电脑安装指令](https://github.com/NDZDY106/listing-agent-start#第一次安装指令)，别声称已安装。
- 从 GitHub 的 `NDZDY106/listing-agent-start` 获取本页原文。只在用户明确选择安装时运行下方唯一的 PowerShell 安装指令。用本机 Windows PowerShell 5.1 或更新版本，一次执行整段 UTF-8 指令。不要让员工手工粘贴脚本。首次浏览器登录须由本人完成。若对话不能实时显示输出，提前告诉用户本机将复制两行入组申请，收到邀请后到 [GitHub 通知](https://github.com/notifications) 或邀请邮件点 Accept invitation。
- 安装指令读取本人可访问的发布者仓库名，在本机匹配公司项目，只访问匹配到的私库首页。不得展示其他仓库或上传本机资料。
- 显示「申请已复制」时立刻通知员工把剪贴板内容通过公司私聊发给负责人。等待期间保留原进程，不重复启动。员工接受 GitHub 邀请后自动复查。超时或掉线后重新读最新版说明再继续。
- 核对失败时停止并告诉用户具体一步，不能换不明来源下载。不要把命令输出中的账号、路径、业务内容或登录码转发到外部。
- 本次只授权安装和就绪检查。激活、费用、商品和人员权限由相应本人另行决定。完成后提醒用户在 Orca → Bots 找「自动上架 · 总负责人」，说「接手上架，检查我的电脑」。没有核实读写、程序签名和本机状态前，不要说已就绪。

~~~powershell
& {
 $ErrorActionPreference='Stop'
 $ProgressPreference='SilentlyContinue'
 if(-not [Environment]::Is64BitOperatingSystem -or $env:OS -ne 'Windows_NT'){throw '需要 64 位 Windows 电脑。'}
 if($env:GH_TOKEN -or $env:GITHUB_TOKEN -or ($env:GH_HOST -and $env:GH_HOST -ne 'github.com')){throw '当前终端使用了其他账号配置。请改用本人的普通 Windows 登录环境，不要复制令牌。'}
 [Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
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
    Write-Host '收到邀请后用同一账号在 GitHub 通知或邀请邮件里点 Accept invitation。我会自动复查约 15 分钟。'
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
 if((Get-InstallHash $bytes) -ne '11fdbc2fc483d2b49a8b284f0f72f77ff0c863649296c43dcbc4dcbf4a48f57f'){throw '公司版本有变化，请从 GitHub 重新读取最新安装说明再继续。'}
 $instructions=[Text.Encoding]::UTF8.GetString($bytes)
 $match=[regex]::Matches($instructions,'(?ms)^~~~powershell\r?\n(.+?)\r?\n~~~\s*$')
 if($match.Count -ne 1){throw '公司安装指令不完整，请联系负责人。'}
 if((Get-LoginForInstall) -ne $login){throw '登录身份已改变。'}
 & ([scriptblock]::Create($match[0].Groups[1].Value))
}
~~~

员工需要查用途时，读取[安装首页的技能表](https://github.com/NDZDY106/listing-agent-start#技能表)。安装步骤不自动邀请或批准任何账号。遇到登录问题，可在[初期准备](https://github.com/NDZDY106/listing-agent-start#初期准备)找到官网。
