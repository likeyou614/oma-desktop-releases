# oma-desktop-releases

这里只放 **omp 桌面端** 的更新文件，供应用内「设置 → 应用更新」检查更新使用；源码在私有仓库。

- `latest.json`：最新版本清单（版本号、安装包地址、SHA-256、更新说明）。
- Releases：各版本的 Windows 安装包 `omp-<版本>-x64.exe`。

`latest.json` 格式：

```json
{
  "version": "0.1.1",
  "urls": [
    "https://gh-proxy.com/https://github.com/likeyou614/oma-desktop-releases/releases/download/v0.1.1/omp-0.1.1-x64.exe",
    "https://github.com/likeyou614/oma-desktop-releases/releases/download/v0.1.1/omp-0.1.1-x64.exe"
  ],
  "sha256": "<安装包 SHA-256，64 位小写十六进制>",
  "notes": "更新说明"
}
```