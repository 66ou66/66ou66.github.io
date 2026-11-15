# 让 AI 上 GitHub 前先开加速器:一个 Skill 与四个坑

> 2026-11-15

## 需求

我平时经常让 AI 助手去 GitHub 上找东西:搜个库、抓个 README、下个 Release。问题是 GitHub 直连时好时坏——同一台机器,同一个请求,有时候几秒能通,有时候直接超时。我的习惯是开着 Watt Toolkit(原 Steam++)加速,但每次让 AI 干活前都得自己先确认加速器开没开,忘了就看着它在那儿超时重试,干着急。

想法很直接:**把这个前置动作固化成一个 Qoder Skill**,让 AI 访问 GitHub 之前自己检查加速器,没开就自己开,开好了再干活。

整个开发是我提需求、Qoder 动手实现加实测。听起来是个小工具,实际踩了四个坑,有一个还是"开了加速反而把 git 搞挂"这种反直觉的。

## 第一步:搞清楚"加速器开着"到底指什么

最直觉的判断是看进程在不在。但这是错的:Watt Toolkit 可以程序开着、加速停着。**进程在 ≠ 加速生效。**

拆开看它的加速原理:Watt Toolkit 往 hosts 文件里写一批条目,把 github.com 这些域名指到 127.0.0.1,然后本地起一个反向代理监听 443 端口(进程名叫 `Steam++.Accelerator`),请求先到它那儿,再由它转发出去。

所以"加速生效"的判定是两个条件同时成立:

1. hosts 里有 github 域名指向 127.0.0.1 的条目
2. 本机 443 端口有监听

缺一不可。这不是理论洁癖——后面终测时我真遇到了"hosts 残留但代理进程死了"的状态,那时候 GitHub 是彻底打不开的:请求被 hosts 劫到本地,本地却没人接。如果只查 hosts 就判定"加速开着",会死得很惨。

判定代码就这么几行:

```powershell
function Test-AccelActive {
    $hostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"
    $ghLocal = @(Get-Content $hostsPath | Where-Object { $_ -match '^\s*127\.0\.0\.1\s' -and $_ -match 'github' })
    if ($ghLocal.Count -eq 0) { return $false }
    $listeners = @(Get-NetTCPConnection -LocalPort 443 -State Listen)
    return ($listeners.Count -gt 0)
}
```

## 第二步:找到命令行入口

总不能每次让 AI 去点 GUI。查了文档,Watt Toolkit 支持 `-clt` 命令行:

```
Steam++.exe -clt c -silence    # 静默启动,不弹主窗口
Steam++.exe -clt proxy -on     # 开启加速
```

实测冷启动:两条命令下去,hosts 里出现 29 条 github 条目,443 端口监听,HEAD github.com 返回 200,1.6 秒。通了。

到这儿我以为大功告成,结果刚开始写检测脚本就栽了。

## 坑一:Git Bash 把 PowerShell 的 $_ 吃了

第一版检测命令想偷懒,直接在 Git Bash 里一行流:

```bash
powershell.exe -Command "Get-Process | Where-Object { $_.Name -match 'steam' } ..."
```

跑出来 435KB 的报错。原因:bash 的双引号会先展开 `$_`(bash 里它是"上一条命令的最后一个参数"),等 PowerShell 拿到手,`$_` 已经变成了 `extglob` 这种莫名其妙的东西,于是每个管道对象都报一次"无法识别为 cmdlet"。

教训:**复杂 PowerShell 一律写成 .ps1 文件,用 `-File` 跑**,别在 bash 双引号里塞脚本。这个坑跟 Watt Toolkit 没关系,但它是整个开发的第一跤,值得记。

## 坑二:连通性探测会抽风

脚本里加了一个端到端探测:HEAD https://github.com,6 秒超时。逻辑上"加速开着 + 探测通"才算就绪。

实测打脸:加速明明开着,探测偶尔就是 6 秒超时;紧接着再跑一次,375ms 就通了。线路瞬时抖动,单次探测根本不可信。

改成最多重试 3 次、每次间隔 2 秒:

```powershell
for ($i = 1; $i -le 3; $i++) {
    try {
        $r = Invoke-WebRequest -Uri 'https://github.com' -Method Head -TimeoutSec 6 -UseBasicParsing
        $ok = $true; break
    } catch {
        if ($i -lt 3) { Start-Sleep 2 }
    }
}
```

顺带一个数据:直连 HEAD 要 3596ms,加速后快的时候 300 多毫秒,慢的时候两秒多。加速确实有用,但"有用"不等于"每次都稳",重试是必须的。

## 坑三:UAC 弹窗轰炸

这是最大的坑。Watt Toolkit 的程序清单写死了 `requireAdministrator`——它必须管理员权限运行(改 hosts 需要)。而我的 UAC 是默认提示模式。

于是每启动一个 Steam++.exe 实例,就弹一次 UAC 授权窗。冷启动流程要启动两次实例(一次 `-clt c -silence` 拉起主程序,一次 `-clt proxy -on` 转发开加速命令),也就是**至少弹两次窗**。更阴的是:测试时我发过 `-clt shutdown` 和 `-clt proxy -off`,全都"没生效"——排查半天才反应过来,那些命令对应的 UAC 弹窗被忽略了,命令根本没送达。不是 CLI 坏了,是权限没给。

解法:**把整个启动流程包进一次提权调用**。脚本自己重新调用自己,以管理员身份跑 `start` 模式;在已经提权的上下文里再启动 Steam++.exe,就不会再弹窗了。全程只弹一次 UAC:

```powershell
function Invoke-StartElevated {
    Write-Host 'ACTION: requesting elevation (a UAC prompt will appear - click Yes to allow)'
    Start-Process -FilePath 'powershell.exe' -Verb RunAs -WindowStyle Hidden -ArgumentList @(
        '-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', "`"$PSCommandPath`"", '-Mode', 'start'
    )
    # 轮询加速状态,最多等 60 秒——给人留出点弹窗的时间
    $deadline = (Get-Date).AddSeconds(60)
    while ((Get-Date) -lt $deadline) {
        Start-Sleep 3
        if (Test-AccelActive) { return $true }
    }
    return $false
}
```

加速已经开着的时候走快速路径,一次窗都不弹。

## 坑四:开了加速,git clone 反而挂了

技能做完,顺手拿自己的博客仓库试 git clone,结果:

```
fatal: unable to access 'https://github.com/...': schannel: next InitializeSecurityContext
failed: CRYPT_E_NO_REVOCATION_CHECK (0x80092012)
```

加速开着,浏览器上 GitHub 飞快,git 却连不上。反直觉,但原因很合理:

Watt Toolkit 的反代是**中间人**式的——它用自己的根证书(颁发者 `SteamTools Certificate`)给 github.com 现签一张证书。浏览器信任它,因为根证书装进了系统信任区。但 git for Windows 默认用 schannel(Windows TLS),schannel 会去查证书吊销状态,这张自签 CA 根本没有 CRL/OCSP 可查,于是直接拒绝。

先试了网上常见的 `http.schannelCheckRevoke=false`,在 git 2.52 上实测**无效**。有效的路是换 openssl 后端,并把 Watt 的根证书并进 CA 包:

```powershell
# 从系统信任区导出 SteamTools 根证书(PEM),追加到 git 自带 ca-bundle.crt 的副本里
$ca = Get-ChildItem Cert:\CurrentUser\Root | Where-Object { $_.Subject -match 'SteamTools' } | Select-Object -First 1
$b64 = [Convert]::ToBase64String($ca.Export('Cert'), 'InsertLineBreaks')
```

```bash
# 合并包的路径由脚本的 gitca 模式打印,然后 git 命令带上:
git -c http.sslBackend=openssl -c http.sslCAInfo="<合并包路径>/git-ca-watt.crt" clone <url>
```

克隆立刻成功。这个修复后来做成了脚本的 `gitca` 模式,一条命令生成合并证书包。顺带一提:`gh` CLI 用的是 Go 自带 TLS,不做 schannel 那套吊销检查,完全不受影响——所以排查时 gh api 一直好好的,只有 git 挂,这个差异本身也是线索。

**这个坑不修,技能里"加速后 git clone 照样通"的说法就是错的。** 加速器不是万能的,它自己也会制造新问题,技能得连这个一起管。

## 终测:从崩溃现场恢复

最后做了一次严苛测试:提权强杀 Watt Toolkit 全部进程,制造"崩溃现场"——hosts 残留 29 条 github 条目、443 无人监听、GitHub 连接被拒(connection refused)。

跑技能的 `ensure` 模式(输出节选):

```
PROCESS: not-running
HOSTS: github-to-localhost=29
PORT443: none
ACCEL: OFF
ACTION: requesting elevation (a UAC prompt will appear - click Yes to allow)
ACTION: acceleration is now active
ACCEL: ON
GITHUB: reachable HTTP 200, attempt 1 in 1640ms
RESULT: OK
```

一次 UAC,自动拉起,恢复。快速路径(加速已开)也测了:零弹窗,直接放行。

## 技能成品

最终就两个文件:

```
github-accel/
├── SKILL.md              # 触发条件 + 处理流程
└── scripts/
    └── watt-accel.ps1    # check / start / ensure / gitca 四个模式
```

SKILL.md 的 frontmatter 里,`description` 是触发器——写清楚"什么时候用",AI 才会在对的时机加载它:

```yaml
---
name: github-accel
description: 访问 GitHub 前的加速器前置检查(本机 Watt Toolkit/Steam++)。凡是要打开/搜索/抓取 github.com 页面、git clone/fetch/pull GitHub 仓库、下载 GitHub Release 或 raw 文件、用 gh 或 GitHub API 之前,先调用本技能确保 Watt Toolkit 加速已开启……
---
```

正文是给 AI 看的操作手册:跑哪条命令、退出码怎么分支(0 就绪 / 1 启动失败 / 2 没装 / 3 加速开着但连不上)、什么时候该停下来问人。脚本退出码和文档一一对应,AI 不用猜。

## 踩坑清单

| 现象 | 真实原因 |
|---|---|
| 进程在就判定"加速开着",结果 GitHub 打不开 | 加速生效 = hosts 劫持 + 443 监听,缺一不可 |
| Git Bash 里跑 PowerShell 报 435KB 错误 | bash 双引号先展开了 `$_`,改用 `-File` 跑 .ps1 |
| 加速开着,探测偶尔超时 | 线路瞬时抖动,单次探测不可信,要重试 |
| 冷启动弹好几次 UAC;`-off`/`shutdown` 像失效 | 每个 exe 实例各弹一次;被忽略的弹窗让命令没送达 |
| 开加速后 git clone 报 CRYPT_E_NO_REVOCATION_CHECK | Watt 自签 CA 做 MITM,schannel 吊销检查失败;换 openssl + 合并 CA |

## 完整脚本

`watt-accel.ps1`,四个模式:`check` 只查不动,`start` 启动并开加速,`ensure` 检查→必要时启动→复查→探测(技能默认走这个),`gitca` 生成 git 用的合并证书包。

```powershell
# watt-accel.ps1 - Ensure Watt Toolkit (Steam++) acceleration is ON before GitHub access
# Usage: powershell -NoProfile -ExecutionPolicy Bypass -File watt-accel.ps1 -Mode check|start|ensure
# Exit codes: 0 = accel ON and GitHub reachable
#             1 = acceleration OFF / failed to enable
#             2 = Watt Toolkit not found
#             3 = accel ON but GitHub unreachable
# Note: Watt Toolkit requires admin. Cold start triggers ONE UAC prompt (user must click Yes).
#       When acceleration is already on, no prompt appears.
param(
    [ValidateSet('check', 'start', 'ensure', 'gitca')]
    [string]$Mode = 'ensure'
)

$ErrorActionPreference = 'SilentlyContinue'
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

function Test-IsAdmin {
    $id = [Security.Principal.WindowsIdentity]::GetCurrent()
    return (New-Object Security.Principal.WindowsPrincipal($id)).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
}

function Find-WattProcess {
    Get-Process | Where-Object { $_.Name -match '^Steam\+\+$|^Watt' } | Select-Object -First 1
}

function Find-WattInstall {
    param($Proc)
    if ($Proc -and $Proc.Path -and (Test-Path $Proc.Path)) { return $Proc.Path }
    $keys = @(
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
    )
    $entry = Get-ItemProperty $keys | Where-Object { $_.DisplayName -match 'Watt Toolkit|Steam\+\+' } | Select-Object -First 1
    if ($entry) {
        if ($entry.InstallLocation) {
            foreach ($exe in @('Steam++.exe', 'Watt Toolkit.exe')) {
                $p = Join-Path $entry.InstallLocation $exe
                if (Test-Path $p) { return $p }
            }
        }
        if ($entry.DisplayIcon) {
            $icon = ($entry.DisplayIcon -split ',')[0].Trim('"')
            if (Test-Path $icon) { return $icon }
        }
    }
    $appx = Get-AppxPackage | Where-Object { $_.Name -match 'SteamTools|Watt' } | Select-Object -First 1
    if ($appx -and $appx.InstallLocation) {
        foreach ($exe in @('Steam++.exe', 'Watt Toolkit.exe')) {
            $p = Join-Path $appx.InstallLocation $exe
            if (Test-Path $p) { return $p }
        }
    }
    $candidates = @(
        "$env:ProgramFiles\Watt Toolkit\Steam++.exe",
        "${env:ProgramFiles(x86)}\Watt Toolkit\Steam++.exe",
        "$env:LOCALAPPDATA\Programs\Watt Toolkit\Steam++.exe",
        "$env:ProgramFiles\Steam++\Steam++.exe",
        "${env:ProgramFiles(x86)}\Steam++\Steam++.exe",
        "$env:LOCALAPPDATA\Programs\Steam++\Steam++.exe"
    )
    foreach ($c in $candidates) { if (Test-Path $c) { return $c } }
    return $null
}

function Test-AccelActive {
    $hostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"
    $ghLocal = @(Get-Content $hostsPath | Where-Object { $_ -match '^\s*127\.0\.0\.1\s' -and $_ -match 'github' })
    if ($ghLocal.Count -eq 0) { return $false }
    $listeners = @(Get-NetTCPConnection -LocalPort 443 -State Listen)
    return ($listeners.Count -gt 0)
}

function Get-AccelState {
    $proc = Find-WattProcess
    $install = Find-WattInstall -Proc $proc
    $hostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"
    $ghLocal = @(Get-Content $hostsPath | Where-Object { $_ -match '^\s*127\.0\.0\.1\s' -and $_ -match 'github' })
    $listeners = @(Get-NetTCPConnection -LocalPort 443 -State Listen)
    $on = ($ghLocal.Count -gt 0) -and ($listeners.Count -gt 0)
    return @{
        Proc       = $proc
        Install    = $install
        HostsLocal = $ghLocal.Count
        Listeners  = $listeners
        On         = $on
    }
}

function Write-State {
    param($s)
    if ($s.Proc) {
        $pathInfo = ''
        if ($s.Proc.Path) { $pathInfo = " path=$($s.Proc.Path)" }
        Write-Host "PROCESS: running pid=$($s.Proc.Id) name=$($s.Proc.Name)$pathInfo"
    } else {
        Write-Host 'PROCESS: not-running'
    }
    if ($s.Install) { Write-Host "INSTALL: $($s.Install)" } else { Write-Host 'INSTALL: NOT-FOUND' }
    Write-Host "HOSTS: github-to-localhost=$($s.HostsLocal)"
    if ($s.Listeners.Count -gt 0) {
        $desc = ($s.Listeners | ForEach-Object { "$($_.LocalAddress):$($_.LocalPort) pid=$($_.OwningProcess)" }) -join '; '
        Write-Host "PORT443: listening $desc"
    } else {
        Write-Host 'PORT443: none'
    }
    if ($s.On) { Write-Host 'ACCEL: ON' } else { Write-Host 'ACCEL: OFF' }
}

function Test-GitHub {
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    $ok = $false
    $detail = ''
    for ($i = 1; $i -le 3; $i++) {
        try {
            $r = Invoke-WebRequest -Uri 'https://github.com' -Method Head -TimeoutSec 6 -UseBasicParsing
            $ok = $true
            $detail = "HTTP $($r.StatusCode), attempt $i"
            break
        } catch {
            $msg = $_.Exception.Message
            if ($msg.Length -gt 120) { $msg = $msg.Substring(0, 120) }
            $detail = $msg
            if ($i -lt 3) { Start-Sleep 2 }
        }
    }
    $sw.Stop()
    if ($ok) { Write-Host "GITHUB: reachable $detail in $($sw.ElapsedMilliseconds)ms" }
    else { Write-Host "GITHUB: unreachable after 3 attempts ($detail) in $($sw.ElapsedMilliseconds)ms" }
    return $ok
}

function Start-WattAccelDirect {
    # Elevated worker: no UAC prompts inside this context.
    $s = Get-AccelState
    $exe = $s.Install
    if (-not $exe) { Write-Host 'ERROR: Steam++.exe not found'; return $false }
    if (-not $s.Proc) {
        Write-Host 'ACTION: launching Watt Toolkit silently (-clt c -silence)'
        Start-Process -FilePath $exe -ArgumentList '-clt', 'c', '-silence'
        $deadline = (Get-Date).AddSeconds(20)
        while ((Get-Date) -lt $deadline) {
            Start-Sleep 2
            if (Find-WattProcess) { break }
        }
        if (-not (Find-WattProcess)) {
            Write-Host 'ERROR: Watt Toolkit process did not appear within 20s'
            return $false
        }
    }
    Write-Host 'ACTION: enabling acceleration (-clt proxy -on)'
    Start-Process -FilePath $exe -ArgumentList '-clt', 'proxy', '-on'
    $deadline = (Get-Date).AddSeconds(30)
    while ((Get-Date) -lt $deadline) {
        Start-Sleep 2
        if (Test-AccelActive) {
            Write-Host 'ACTION: acceleration is now active'
            return $true
        }
    }
    Write-Host 'ERROR: acceleration did not become active within 30s'
    return $false
}

function Invoke-StartElevated {
    # Re-invoke this script elevated (-Mode start): exactly ONE UAC prompt for the whole flow.
    Write-Host 'ACTION: requesting elevation (a UAC prompt will appear - click Yes to allow)'
    try {
        Start-Process -FilePath 'powershell.exe' -Verb RunAs -WindowStyle Hidden -ErrorAction Stop -ArgumentList @(
            '-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', "`"$PSCommandPath`"", '-Mode', 'start'
        )
    } catch {
        Write-Host "ERROR: elevation request failed or was declined ($($_.Exception.Message))"
        return $false
    }
    $deadline = (Get-Date).AddSeconds(60)
    while ((Get-Date) -lt $deadline) {
        Start-Sleep 3
        if (Test-AccelActive) {
            Write-Host 'ACTION: acceleration is now active'
            return $true
        }
    }
    Write-Host 'ERROR: acceleration not active within 60s (UAC not approved or start failed; log: %TEMP%\watt-accel-start.log)'
    return $false
}

# ---- main ----
if ($Mode -eq 'gitca') {
    # Build a CA bundle that trusts Watt Toolkit's MITM root, for git's openssl backend.
    $ca = Get-ChildItem Cert:\CurrentUser\Root, Cert:\LocalMachine\Root | Where-Object { $_.Subject -match 'SteamTools' } | Select-Object -First 1
    if (-not $ca) { Write-Host 'GITCA: SteamTools root CA not found (is acceleration installed?)'; exit 1 }
    $gitExe = (Get-Command git).Source
    if (-not $gitExe) { Write-Host 'GITCA: git not found on PATH'; exit 1 }
    $dir = Split-Path $gitExe
    $bundle = $null
    for ($i = 0; $i -lt 3 -and -not $bundle; $i++) {
        foreach ($rel in @('etc\ssl\certs\ca-bundle.crt', 'ssl\certs\ca-bundle.crt', 'mingw64\etc\ssl\certs\ca-bundle.crt', 'usr\ssl\certs\ca-bundle.crt')) {
            $p = Join-Path $dir $rel
            if (Test-Path $p) { $bundle = $p; break }
        }
        $dir = Split-Path $dir
    }
    if (-not $bundle) { Write-Host 'GITCA: git ca-bundle.crt not found'; exit 1 }
    $b64 = [Convert]::ToBase64String($ca.Export('Cert'), 'InsertLineBreaks')
    $out = Join-Path $env:TEMP 'git-ca-watt.crt'
    Get-Content $bundle | Set-Content $out -Encoding Ascii
    Add-Content $out "-----BEGIN CERTIFICATE-----`n$b64`n-----END CERTIFICATE-----" -Encoding Ascii
    Write-Host "GITCA: $out"
    Write-Host "USE: git -c http.sslBackend=openssl -c http.sslCAInfo=`"$out`" <your-git-command>"
    exit 0
}

$state = Get-AccelState

if ($Mode -eq 'check') {
    Write-State $state
    $ghOk = Test-GitHub
    if (-not $state.Install -and -not $state.Proc) { Write-Host 'RESULT: NOT-INSTALLED'; exit 2 }
    if ($state.On) {
        if ($ghOk) { Write-Host 'RESULT: OK'; exit 0 }
        Write-Host 'RESULT: ACCEL-ON-GITHUB-UNREACHABLE'; exit 3
    }
    Write-Host 'RESULT: NEED-START'; exit 1
}

if ($Mode -eq 'start') {
    if (Test-IsAdmin) {
        Start-Transcript -Path (Join-Path $env:TEMP 'watt-accel-start.log') -Append | Out-Null
        $ok = Start-WattAccelDirect
        Stop-Transcript | Out-Null
        if ($ok) { exit 0 } else { exit 1 }
    }
    $ok = Invoke-StartElevated
    if ($ok) { exit 0 } else { exit 1 }
}

# ensure
if (-not $state.Install -and -not $state.Proc) {
    Write-State $state
    Write-Host 'RESULT: NOT-INSTALLED'
    exit 2
}
if ($state.On) {
    Write-State $state
    Write-Host 'ACTION: acceleration already on; nothing to start'
    $ghOk = Test-GitHub
    if ($ghOk) { Write-Host 'RESULT: OK'; exit 0 }
    Write-Host 'RESULT: ACCEL-ON-GITHUB-UNREACHABLE'; exit 3
}

Write-State $state
$null = Invoke-StartElevated
$final = Get-AccelState
Write-State $final
if (-not $final.On) { Write-Host 'RESULT: FAILED'; exit 1 }
$ghOk = Test-GitHub
if ($ghOk) { Write-Host 'RESULT: OK'; exit 0 }
Write-Host 'RESULT: ACCEL-ON-GITHUB-UNREACHABLE'; exit 3
```

## 总结

回头看,这个技能固化下来的其实是两样东西:我每次都要手动做的前置动作,和排查时踩过的坑。前者省时间,后者防复发——"进程在 ≠ 加速生效"和"加速会让 git 挂"这两条,不写进技能,下次换个会话照样重新踩一遍。

最大的教训是判定要看效果,不要看表象。查进程多简单啊,但 hosts 加端口才是加速真正生效的证据;同样,探测通一次不算通,重试三次才有底气说"就绪"。提权那事也类似:需要管理员的流程,整体提权一次做完就好,每一步各弹一次窗纯属折磨人。

还有一点没想到:加速器自己也是坑源。它解决连通性的同时引入了证书问题,git 就栽在这上面。工具链得跟着一起适配,不然"加速"反而成了新的故障点。

尚未解决的:那一次 UAC 点击省不掉(除非用计划任务做免提权启动,后续再折腾);Watt 线路真抽风时,技能只能重试加如实报告,不会替我反复重启加速器。