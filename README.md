# AutoVideo

本仓库用于存放 **video 项目** 导出的演示视频。

## 视频位置

请将两个视频文件放到 [`videos/`](./videos/) 目录下（例如 `video1.mp4`、`video2.mp4`）。

## 上传到 GitHub（本地命令）

在仓库根目录执行：

```powershell
cd E:\NURECRES\AutoVideo
git add .
git status
git commit -m "Add demo videos"
git push -u origin main
```

### 大文件说明

- GitHub 对**单个文件**有约 **100MB** 的限制；若视频更大，请使用 [Git LFS](https://git-lfs.com/)，或把视频放到 **GitHub Releases** / 网盘并在 README 里放链接。

## 使用 Git LFS（可选，适合大视频）

```powershell
git lfs install
git lfs track "*.mp4"
git add .gitattributes
git add videos/*.mp4
git commit -m "Add videos with LFS"
git push -u origin main
```
