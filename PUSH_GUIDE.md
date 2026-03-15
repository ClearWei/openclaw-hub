# GitHub 推送指南

## 快速推送步骤

### 1. 使用 GitHub CLI 登录
```bash
gh auth login
# 选择：GitHub.com → HTTPS → 浏览器登录（推荐）
```

### 2. 推送仓库
```bash
cd ~/.openclaw/workspace-developer/openclaw-hub
git push -u origin main
```

### 3. 启用 GitHub Pages
访问：https://github.com/clear2025/openclaw-hub/settings/pages

选择 Source: Deploy from a branch → Branch: main → / (root) → Save

---

## 备选方案：使用 Personal Access Token

如果 GitHub CLI 不可用：

1. 访问 https://github.com/settings/tokens
2. 生成新 Token（classic），勾选 `repo` 权限
3. 使用 Token 推送：
```bash
git push https://YOUR_TOKEN@github.com/clear2025/openclaw-hub.git main
```

---

## 网站预览

推送成功后，几分钟后可通过以下地址访问：

**https://clear2025.github.io/openclaw-hub**

---

## 文件说明

- `index.html` - 网站主页面（已包含 DeepSeek V3.2 模型信息）
- `README.md` - 项目说明文档
- `.github/workflows/deploy.yml` - GitHub Actions 自动部署配置
