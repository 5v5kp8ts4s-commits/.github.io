# GitHub Pages 部署指南

## 准备工作

1. 确保您已经在GitHub上创建了一个仓库，命名为 `danica-portfolio`
2. 确保您的GitHub用户名已正确配置（请根据实际情况修改）

## 部署步骤

### 第一步：更新配置
确保 `package.json` 中的 `homepage` 字段已正确设置：
```json
"homepage": "https://danica-github.github.io/danica-portfolio"
```

### 第二步：本地测试
```bash
# 安装依赖
npm install

# 本地预览
npm run dev
```

### 第三步：部署到GitHub Pages
```bash
# 构建并部署
npm run deploy
```

## 注意事项

1. **修改GitHub用户名**：请将 `package.json` 中的 `danica-github` 替换为您的实际GitHub用户名
2. **仓库名称**：确保GitHub仓库名称与配置中的 `danica-portfolio` 一致
3. **首次部署**：第一次部署可能需要几分钟时间
4. **访问地址**：部署完成后，您的网站将在 `https://danica-github.github.io/danica-portfolio` 上可访问

## 更新部署

每次更新代码后，只需运行：
```bash
npm run deploy
```

## 故障排除

如果遇到部署问题，请检查：
- GitHub仓库是否公开
- 仓库名称是否正确
- GitHub用户名是否正确
- 是否已安装 `gh-pages` 依赖
