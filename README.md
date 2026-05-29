# Model Route Assistant Releases

这是 Model Route Assistant 的公开二进制发布仓库。

## 仓库用途

本仓库只用于发布 Model Route Assistant 的安装包、校验文件和 release notes。

- 源码仓库是 private。
- 本仓库不包含源码。
- 本仓库不包含构建脚本、内部配置或开发历史。

## 下载方式

请从本仓库的 [Releases](../../releases) 页面下载适合你系统的安装包。

常见资产类型可能包括：

- macOS：`.dmg` / `.zip`
- Windows：`.msi` / `.exe`
- Linux：`.AppImage` / `.deb` / `.rpm` / `.tar.gz`

## SHA256 校验

每个 release 通常会附带 `SHA256SUMS.txt`。下载安装包后，可在安装前校验文件完整性。

macOS / Linux：

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Windows PowerShell：

```powershell
Get-FileHash .\<installer-file> -Algorithm SHA256
```

请将输出值与 `SHA256SUMS.txt` 中对应文件的 SHA256 值比对。

## macOS Gatekeeper 提醒

如果 macOS 提示无法打开应用，可能是当前版本尚未签名或尚未完成公证。

你可以尝试：

1. 在 Finder 中右键应用或安装包。
2. 选择“打开”。
3. 在弹出的系统提示中再次确认打开。

如果你不希望绕过 Gatekeeper，请等待后续正式签名或公证版本。

## 安全说明

请只从本仓库 Releases 页面下载 Model Route Assistant 安装包，并在安装前核对 release notes 与 SHA256 校验信息。
