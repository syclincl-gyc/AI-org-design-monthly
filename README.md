# AI组织设计月报网站 v2

## 目标
- 固定公开网址
- 内容可持续迭代
- 更新频率可从月度切换为半月/周度
- 模块可新增、暂停、删除
- Codex/GitHub 可直接更新，不需要重建整个网站

## 文件结构
- `index.html`：公开网站
- `editor.html`：频率与模块编辑器
- `data/site-config.js`：更新频率、观察窗口、版本与模块路线图
- `data/site-data.js`：当前期与归档索引
- `.nojekyll`：GitHub Pages静态发布标记

## 一次性发布（GitHub Pages）
1. 在 GitHub 新建一个 Public repository，建议名称：`ai-org-design-monthly`
2. 把本目录所有文件上传到仓库根目录
3. 打开仓库 Settings → Pages
4. Source 选 `Deploy from a branch`
5. Branch 选 `main`，Folder 选 `/ (root)`，保存
6. 固定网址通常为：
   `https://<你的GitHub用户名>.github.io/ai-org-design-monthly/`

## 日常迭代
- 小改：打开线上 `editor.html`，调整频率与模块，下载新的 `site-config.js`
- 正文改：用 Codex/GitHub 修改 `index.html` 或后续把正文迁移为数据文件
- 网站固定网址不会变化
- 每次更新建议升级 `contentVersion`

## 半月报改法
把 `data/site-config.js` 中：
- `cadence: "monthly"` 改成 `cadence: "semimonthly"`
- `cadenceLabel` 改成具体日期，例如 `每月 5 日与 20 日 · 中国时间 10:00`
同时更新 ChatGPT 已计划任务。
