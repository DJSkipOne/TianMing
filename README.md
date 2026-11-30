# 《天命》自动更新源

这个仓库只做一件事：给《天命启动器》提供「有没有新版本」的答案。

## 文件

- `version.json`：版本清单。启动器每次启动读它，比对版本号。
- Release 里的 `tianming_<版本>.zip`：每个版本的全量游戏包。

## 清单格式

```json
{
  "version": "1.21",
  "url": "https://github.com/DJSkipOne/TianMing/releases/download/v1.21/tianming_1.21.zip",
  "mirrors": ["镜像地址，可留空数组"],
  "size": 472835470,
  "sha256": "...",
  "notes": "更新说明",
  "mandatory": false
}
```

`size` 与 `sha256` 必须和 zip 完全一致，启动器会校验，不一致就放弃更新并保留旧版本。

## 发新版

本机执行（需要 GitHub Token，细粒度即可，只需 Contents 读写）：

```
.\publish_release.ps1 -ExePath "...\天命.exe" -Version 1.22 -Token ghp_xxx -Notes "本次改动"
```

脚本会打包、建 Release、上传 zip、更新 `version.json`。玩家启动器下次启动自动发现并更新。

## 给玩家

下载 `天命启动器.exe` 双击即可。第一次运行若提示「Windows 已保护你的电脑」，点“更多信息 → 仍要运行”。
