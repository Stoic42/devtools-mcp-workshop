# 部署指南

## 部署到 GitHub Pages

### 步骤 1: 创建 GitHub 仓库

1. 登录你的 GitHub 账户
2. 点击右上角的 "+" 按钮，选择 "New repository"
3. 输入仓库名称（例如：`devtools-mcp-website`）
4. 选择 Public（GitHub Pages 免费版需要公开仓库）
5. **不要**初始化 README、.gitignore 或 license（我们已经有了）
6. 点击 "Create repository"

### 步骤 2: 连接本地仓库到 GitHub

在终端中运行以下命令（将 `YOUR_USERNAME` 和 `YOUR_REPO_NAME` 替换为你的实际信息）：

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### 步骤 3: 启用 GitHub Pages

1. 在 GitHub 仓库页面，点击 "Settings" 标签
2. 在左侧菜单中找到 "Pages"
3. 在 "Source" 部分，选择 "GitHub Actions"
4. 保存设置

### 步骤 4: 触发部署

GitHub Actions 工作流会在你推送代码后自动运行。你也可以：

1. 在仓库页面点击 "Actions" 标签
2. 选择 "Deploy to GitHub Pages" 工作流
3. 点击 "Run workflow" 按钮手动触发

### 步骤 5: 访问你的网站

部署成功后，你的网站将在以下 URL 可用：
`https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

首次部署可能需要几分钟时间。你可以在 "Actions" 标签中查看部署进度。

## 故障排除

### 如果部署失败

1. 检查 GitHub Actions 日志中的错误信息
2. 确保仓库设置为 Public（免费账户）
3. 确保 `.github/workflows/deploy.yml` 文件存在且格式正确
4. 确保所有网站文件都在仓库的根目录

### 如果网站无法访问

1. 等待几分钟（首次部署可能需要时间）
2. 检查 GitHub Pages 设置中的 URL
3. 确保所有 HTML 文件使用相对路径（不使用绝对路径）

## 更新网站

要更新网站内容：

1. 修改本地文件
2. 提交更改：
   ```bash
   git add .
   git commit -m "Update website content"
   git push
   ```
3. GitHub Actions 会自动重新部署网站

