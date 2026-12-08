@echo off
chcp 65001 >nul
title 光猫信息一键导出
setlocal
echo ============================================
echo        光猫信息一键导出（烽火 HG6143 系列）
echo ============================================
echo.
echo [1/4] 读取网关地址与 MAC ...
set "PS1=%TEMP%\gw_info_dump.ps1"
powershell -NoProfile -Command "$m='#PS'+'_BEGIN#'; $c=Get-Content -LiteralPath '%~f0' -Raw -Encoding UTF8; $i=$c.IndexOf($m); if($i -lt 0){exit 1}; $c.Substring($i+$m.Length) | Set-Content -LiteralPath '%PS1%' -Encoding UTF8" >nul 2>&1
if not exist "%PS1%" (
    echo     提取内置脚本失败，文件可能被损坏。
    pause
    exit /b 1
)
echo [2/4] 开启 telnet 并登录光猫 ...
echo [3/4] 读取设备信息与密码 ...
powershell -NoProfile -ExecutionPolicy Bypass -File "%PS1%" -OutDir "%~dp0."
del "%PS1%" >nul 2>&1
echo.
echo [4/4] 已关闭 telnet，全部完成。
pause >nul
exit /b 0
#PS_BEGIN#
param([string]$OutDir = ".")
$OutDir = $OutDir.Trim('"').TrimEnd('\'); if (-not $OutDir) { $OutDir = '.' }

$ErrorActionPreference = 'Stop'
$TelnetUser = 'telnetadmin'
$PwdPrefix  = 'FH-nE7jA%5m'

function Get-Gateway {
    try {
        $r = Get-NetRoute -DestinationPrefix '0.0.0.0/0' -ErrorAction Stop |
             Sort-Object RouteMetric | Select-Object -First 1
        if ($r -and $r.NextHop -and $r.NextHop -ne '0.0.0.0') { return $r.NextHop }
    } catch {}
    $line = (ipconfig) | Select-String -Pattern '默认网关|Default Gateway' | Select-Object -First 1
    if ($line) {
        $v = ($line.Line -split ':')[-1].Trim()
        if ($v -match '^\d+\.\d+\.\d+\.\d+$') { return $v }
    }
    return $null
}

function Get-GwMac([string]$ip) {
    foreach ($l in (arp -a $ip 2>$null)) {
        if ($l -match '([0-9a-fA-F]{2}[-:]){5}[0-9a-fA-F]{2}') { return $Matches[0] }
    }
    return $null
}

function Get-LocalIp {
    try {
        (Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway -and $_.IPv4Address } |
            Select-Object -First 1).IPv4Address.IPAddress
    } catch { '' }
}

function Test-Tcp([string]$h, [int]$p) {
    $c = New-Object System.Net.Sockets.TcpClient
    try {
        $ar = $c.BeginConnect($h, $p, $null, $null)
        if ($ar.AsyncWaitHandle.WaitOne(1200) -and $c.Connected) { return $true }
        return $false
    } catch { return $false } finally { $c.Close() }
}

$gw = Get-Gateway
if (-not $gw) {
    Write-Host "    未找到默认网关，请确认已连接光猫的 WiFi 或网线。" -ForegroundColor Red
    exit 1
}
$mac = Get-GwMac $gw
if (-not $mac) {
    Write-Host "    未读到网关 MAC，请先执行 ping $gw 再重试。" -ForegroundColor Red
    exit 1
}
$macKey = ($mac -replace '[-:]', '').ToUpper()
$telPwd = $PwdPrefix + $macKey.Substring($macKey.Length - 6)
Write-Host "    网关 $gw  MAC $mac"

$base  = "http://${gw}:8080"
$okUrl = "$base/cgi-bin/telnetenable.cgi?telnetenable=1&key=$macKey"
$offUrl = "$base/cgi-bin/telnetenable.cgi?telnetenable=0&key=$macKey"
try {
    $r = Invoke-WebRequest -Uri $okUrl -UseBasicParsing -TimeoutSec 10
    if ($r.Content -match 'telnet开启') { Write-Host "    telnet 已开启" }
} catch {
    Write-Host "    开启 telnet 请求失败：$($_.Exception.Message)" -ForegroundColor Yellow
}

$open = $false
for ($i = 0; $i -lt 10; $i++) {
    if (Test-Tcp $gw 23) { $open = $true; break }
    Start-Sleep -Milliseconds 600
}

$raw = ''
if ($open) {
    # 每次开启 telnet 后守护进程会重启，稍等再连，失败重试一次
    Start-Sleep -Milliseconds 1500
    for ($attempt = 1; $attempt -le 2; $attempt++) {
        $client = New-Object System.Net.Sockets.TcpClient
        try {
            $client.Connect($gw, 23)
            $stream = $client.GetStream()
            $stream.ReadTimeout = 1000
            $script:acc = ''

            function Read-Chunk([int]$ms = 400) {
                $sb  = New-Object System.Text.StringBuilder
                $end = (Get-Date).AddMilliseconds($ms)
                while ((Get-Date) -lt $end) {
                    if ($stream.DataAvailable) {
                        $buf = New-Object byte[] 4096
                        $n = $stream.Read($buf, 0, $buf.Length)
                        if ($n -gt 0) { [void]$sb.Append([Text.Encoding]::ASCII.GetString($buf, 0, $n)) }
                    } else {
                        Start-Sleep -Milliseconds 60
                    }
                }
                return $sb.ToString()
            }

            function Wait-For([string]$pattern, [int]$timeoutMs = 8000) {
                $end = (Get-Date).AddMilliseconds($timeoutMs)
                while ((Get-Date) -lt $end) {
                    $c = Read-Chunk 400
                    if ($c) {
                        $script:acc += $c
                        if ($script:acc -match $pattern) { return $true }
                    }
                }
                return $false
            }

            function Send-Line([string]$s) {
                $b = [Text.Encoding]::ASCII.GetBytes($s + "`r`n")
                $stream.Write($b, 0, $b.Length)
                $stream.Flush()
                Start-Sleep -Milliseconds 200
            }

            if (-not (Wait-For 'ogin:\s*$' 6000)) { throw '等待 Login 提示超时' }
            Send-Line $TelnetUser
            if (-not (Wait-For 'assword:\s*$' 6000)) { throw '等待 Password 提示超时' }
            Send-Line $telPwd
            if (-not (Wait-For '\$\s*$' 8000)) { throw 'telnet 登录失败，密码可能不匹配' }
            Write-Host "    telnet 登录成功"
            Send-Line 'load_cli factory'
            if (-not (Wait-For 'factorydir#' 10000)) { throw '进入工厂模式失败' }

            $cmds = @(
                'show device_model', 'show version', 'show vendor_id',
                'show device_sn', 'show gpon_sn', 'show area_code',
                'show admin_name', 'show admin_pwd', 'show user_pwd',
                'show ssid2g_name', 'show ssid2g_pwd',
                'show ssid5g_name', 'show ssid5g_pwd',
                'show br0_mac', 'show internet_mac', 'show factorymode'
            )
            foreach ($cmd in $cmds) {
                $script:acc = ''
                Send-Line $cmd
                [void](Wait-For 'factorydir#' 8000)
                $raw += $script:acc
            }
            Send-Line 'exit'
            [void](Wait-For 'Disconnected|Bye' 3000)
            break
        } catch {
            Write-Host "    第 $attempt 次读取失败：$($_.Exception.Message)" -ForegroundColor Yellow
            $raw = ''
            Start-Sleep -Milliseconds 1500
        } finally {
            try { $client.Close() } catch {}
        }
    }
} else {
    Write-Host "    23 端口未打开，无法读取设备信息。" -ForegroundColor Red
}

try { Invoke-WebRequest -Uri $offUrl -UseBasicParsing -TimeoutSec 10 | Out-Null } catch {}

function Pick([string]$pattern) {
    if ($raw -match $pattern) { return $Matches[1].Trim() }
    return '（未读到）'
}

$model  = Pick 'device_model=([^\r\n]+)'
$vendor = Pick 'vendor_id=([^\r\n]+)'
$sn     = Pick 'device_sn=([^\r\n]+)'
$gponSn = Pick 'gpon_sn=([^\r\n]+)'
$area   = Pick 'area_code=([^\r\n]+)'
$admNm  = Pick 'admin_name=([^\r\n]+)'
$admPw  = Pick 'admin_pwd=([^\r\n]+)'
$usrPw  = Pick '(?:User_pwd|user_pwd)=([^\r\n]+)'
$s2n    = Pick 'ssid2g_name=([^\r\n]+)'
$s2p    = Pick 'ssid2g_pwd=([^\r\n]+)'
$s5n    = Pick 'ssid5g_name=([^\r\n]+)'
$s5p    = Pick 'ssid5g_pwd=([^\r\n]+)'
$brMac  = Pick 'br0_mac=([^\r\n]+)'
$wanMac = Pick 'internet_mac=([^\r\n]+)'
$swVer  = Pick 'Software version:\s*([^\r\n]+)'
$hwVer  = Pick 'Hardware version:\s*([^\r\n]+)'
$genT   = Pick 'Generate time:\s*([^\r\n]+)'
$facMd  = Pick 'factorymode=([^\r\n]+)'

# ---------- 4.1 用超级密码登录网页接口，取 LOID 与宽带账号 ----------
function Sha256Hex([string]$s) {
    $x = [Security.Cryptography.SHA256]::Create()
    (($x.ComputeHash([Text.Encoding]::UTF8.GetBytes($s)) | ForEach-Object { $_.ToString('x2') }) -join '')
}
function FhKey { [Text.Encoding]::UTF8.GetBytes('opqrstuvwxyz{|}~') }
function FhEnc([string]$p) {
    $k = FhKey; $a = [Security.Cryptography.Aes]::Create()
    $a.Mode = 'CBC'; $a.Padding = 'PKCS7'; $a.Key = $k; $a.IV = $k
    $e = $a.CreateEncryptor(); $d = [Text.Encoding]::UTF8.GetBytes($p)
    (($e.TransformFinalBlock($d, 0, $d.Length) | ForEach-Object { $_.ToString('x2') }) -join '')
}
function FhDec([string]$hex) {
    if (-not $hex -or $hex.Length % 2) { return '' }
    try {
        $k = FhKey; $a = [Security.Cryptography.Aes]::Create()
        $a.Mode = 'CBC'; $a.Padding = 'PKCS7'; $a.Key = $k; $a.IV = $k
        $by = New-Object byte[] ($hex.Length / 2)
        for ($i = 0; $i -lt $by.Length; $i++) { $by[$i] = [Convert]::ToByte($hex.Substring($i * 2, 2), 16) }
        $d = $a.CreateDecryptor()
        [Text.Encoding]::UTF8.GetString($d.TransformFinalBlock($by, 0, $by.Length)).Trim()
    } catch { '' }
}

$loid = '（未读到）'; $pppUser = '（未读到）'; $pppPwd = '（未读到）'; $pppVlan = ''
if ($admNm -ne '（未读到）' -and $admPw -ne '（未读到）') {
    try {
        $ua  = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36'
        $sess = New-Object Microsoft.PowerShell.Commands.WebRequestSession
        $hd  = @{ 'User-Agent' = $ua; 'Referer' = "$base/html/login.html" }
        $ajax = {
            param($m)
            $u = "$base/cgi-bin/ajax?ajaxmethod=$m&_=" + (Get-Random) + "&token=" + [uri]::EscapeDataString($ua)
            (Invoke-WebRequest -Uri $u -WebSession $sess -Headers $hd -UseBasicParsing -TimeoutSec 12).Content
        }
        $lu  = (& $ajax 'get_login_user') | ConvertFrom-Json
        $sid = $lu.sessionid
        $bd  = "username=$([uri]::EscapeDataString($admNm))&loginpd=$(FhEnc (Sha256Hex $admPw))&port=0&sessionid=$sid&ajaxmethod=do_login&_=" + (Get-Random)
        $lr  = (Invoke-WebRequest -Uri "$base/cgi-bin/ajax?ajaxmethod=do_login&_=$(Get-Random)" -Method POST -Body $bd -WebSession $sess -Headers $hd -ContentType 'application/x-www-form-urlencoded' -UseBasicParsing -TimeoutSec 20).Content
        if ($lr -match '"login_result"\s*:\s*0') {
            Write-Host "    网页管理登录成功，读取宽带信息"
            $li = (& $ajax 'get_loid_info') | ConvertFrom-Json
            if ($li.loid -and $li.loid.UserName) { $loid = $li.loid.UserName }

            $wi = (& $ajax 'get_allwan_info') | ConvertFrom-Json
            $w  = $wi.wan | Where-Object { $_.ServiceList -eq 'INTERNET' -and $_.AddressingType -eq 'PPPoE' } | Select-Object -First 1
            if ($w) {
                if ($w.Username) { $pppUser = $w.Username }
                $dec = FhDec $w.Password
                if ($dec) { $pppPwd = $dec }
                $pppVlan = $w.vlanid
            }
        } else {
            Write-Host "    网页管理登录未通过，跳过宽带信息" -ForegroundColor Yellow
        }
    } catch {
        Write-Host "    读取宽带信息失败：$($_.Exception.Message)" -ForegroundColor Yellow
    }
}

$sep = '----------------------------------------------------------------'
$report = @"
================================================================
                 家庭光猫信息报告（自动生成）
================================================================
生成时间：$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')
本机名称：$env:COMPUTERNAME
本机 IP ：$(Get-LocalIp)
光猫网关：$gw
网关 MAC：$mac
管理入口：http://${gw}:8080/

$sep
一、设备信息
$sep
设备型号　：$model
厂商 ID 　：$vendor
设备序列号：$sn
GPON SN 　：$gponSn
所属区域　：$area
软件版本　：$swVer
硬件版本　：$hwVer
生产时间　：$genT
出厂模式　：$facMd
桥接 MAC 　：$brMac
WAN MAC 　：$wanMac

$sep
二、宽带接入信息
$sep
宽带识别码（LOID）：$loid
宽带账号　：$pppUser
宽带密码　：$pppPwd
上网 VLAN 　：$pppVlan

$sep
三、登录账号与密码
$sep
超级管理员账号：$admNm
超级管理员密码：$admPw
普通用户账号　：useradmin
普通用户密码　：$usrPw

$sep
四、WiFi 名称与密码
$sep
2.4G 名称：$s2n
2.4G 密码：$s2p
5G   名称：$s5n
5G   密码：$s5p

$sep
五、telnet 登录方式（临时开启时使用）
$sep
开启：http://${gw}:8080/cgi-bin/telnetenable.cgi?telnetenable=1&key=$macKey
关闭：http://${gw}:8080/cgi-bin/telnetenable.cgi?telnetenable=0&key=$macKey
账号：$TelnetUser
密码：$telPwd

$sep
六、原始输出（排错用）
$sep
$raw
"@

$file = Join-Path $OutDir ('光猫信息_' + (Get-Date -Format 'yyyyMMdd_HHmmss') + '.txt')
Set-Content -LiteralPath $file -Value $report -Encoding UTF8
Write-Host ''
Write-Host "    报告已保存：$file" -ForegroundColor Green
if ($admPw -ne '（未读到）') { Write-Host "    超级密码：$admPw" -ForegroundColor Green }
Start-Process -FilePath notepad.exe -ArgumentList ('"' + $file + '"')
