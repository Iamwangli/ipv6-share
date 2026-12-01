# 通过 IPv6 临时分享文件（Windows / Linux）

用一条命令把当前文件夹变成只读的 HTTP 下载服务，把链接发给对方，对方用浏览器直接下载。文件不经过网盘，也不经过任何第三方服务器。

适合「几十 G 的文件要赶紧发给一个人」这种场景：不用注册、不用上传、不受网盘限速、不用等对方装客户端。

## 两篇教程

- [Windows（PowerShell）](docs/windows.md)
- [Linux（bash）](docs/linux.md)

## 快速开始

Linux 终端：

```bash
ip=$(ip -6 -o addr show scope global up | awk '{print $4}' | grep -Ev '^(fe80|fc|fd|::1|2002)' | head -n1 | cut -d/ -f1 | sed 's/%.*//'); echo "发给对方的链接: http://[$ip]:18182/"; python3 -m http.server 18182 --bind ::
```

Windows PowerShell：

```powershell
$ip=(Get-NetIPAddress -AddressFamily IPv6 | ?{$_.IPAddress -notmatch '^(fe80|fc|fd|::1|2002)' -and $_.PrefixOrigin -ne 'WellKnown'} | Select -First 1 -Expand IPAddress).Split('%')[0]; $u="http://[$ip]:18182/"; $u | Set-Clipboard; Write-Host "发给对方的链接（已复制到粘贴板）: $u" -ForegroundColor Green; python -m http.server 18182 --bind ::
```

## 前提

- 收发双方都有可用的 IPv6（手机流量基本都有，先关 Wi-Fi 测）
- Python 3.8 及以上。`--bind` 对 IPv6 地址的支持从 3.8 开始，更早的版本写 `--bind ::` 会直接报错

## 已知限制

1. **明文 HTTP、无认证、无访问控制**：任何拿到链接的人都能浏览目录、下载文件；`http.server` 默认还会列出目录。只放要分享的文件，必要时加密压缩，传完按 `Ctrl+C` 停掉。
2. **不支持断点续传**：实测带 `Range: bytes=0-1023` 的请求仍返回 `HTTP/1.0 200` 和完整的 `Content-Length`，没有 `206` / `Content-Range`。几十 G 的文件传到一半断了，浏览器只能从头再来。这种场景请改用 `croc`、`rsync` 或分包。
3. **`head -n1` 可能选到废弃地址**：宽带重拨、运营商换前缀后，旧地址会变成 `deprecated`（`preferred_lft 0sec`），但仍出现在 `scope global` 列表里且常排第一。修正版：

   ```bash
   ip=$(ip -6 -o addr show scope global up | grep -v deprecated | awk '{print $4}' | cut -d/ -f1 | grep -Ev '^(fe80|fc|fd|::1|2002)' | head -n1)
   ```

4. **入站可能被拦**：本机防火墙（ufw / firewalld / nftables）、云服务器安全组、家用路由器的 IPv6 防火墙、运营商策略，任何一层都可能让链接打不开。先用手机流量验证。

## 为什么用 IPv6 而不是端口映射

IPv6 是端到端的，不需要 NAT 端口映射就能直连。代价是双方都必须有公网 IPv6 地址，而这一点在近几年才变得普遍。

## 免责声明

本文方法仅用于合法、正当、且已获授权的文件分享，不得用于传播违法信息、恶意软件、侵权内容，或未授权获取、泄露他人数据与商业秘密。分享文件的内容及后果由分享者本人承担。该方法在明文 HTTP 下传输，无身份认证与访问控制，请自行评估风险。方法的可用性受网络环境、IPv6 可达性、防火墙策略及所在单位规定影响，作者不作任何担保。

完整条款见两篇教程文末的「免责声明」一节。

## License

文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权。
