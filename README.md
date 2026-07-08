# 世界模型与生成视频检测论文目录

这是一个可直接挂载到 GitHub Pages 的静态网页项目。入口文件是 `index.html`，论文文本目录是 `paper_catalog.txt`。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `world-model-papers`。
2. 把本文件夹中的这些文件上传到仓库根目录：
   - `index.html`
   - `paper_catalog.txt`
   - `.nojekyll`
   - `README.md`
3. 进入仓库的 `Settings`。
4. 在左侧找到 `Pages`。
5. 在 `Build and deployment` 中选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/ (root)`
6. 点击 `Save`。
7. 等待几分钟后，页面会发布到：
   - `https://你的用户名.github.io/world-model-papers/`

如果仓库名设置为 `你的用户名.github.io`，则主页地址会是：

```text
https://你的用户名.github.io/
```

## 新增论文功能说明

当前网页是纯静态页面。页面里的“新增论文”表单会把新增记录保存到当前浏览器的 `localStorage`，不会自动写回 GitHub 仓库。

如果要永久更新在线网页，有两种简单方式：

1. 在本地修改 `index.html` 中的 `basePapers` 数据，然后提交到 GitHub。
2. 在网页里新增论文后点击“导出新增记录”，把导出的 JSON 内容整理进 `index.html` 再提交。

如果后续希望做成多人在线提交、自动审核、自动更新目录，需要再接一个后端或 GitHub Issues/GitHub Actions 工作流。
