# AI 标书系统

一个基于 HTML/CSS/JavaScript 的静态标书管理系统。

## 功能特性

- 标书生成
- 标书编辑
- 标书检查
- 知识库管理
- 模板管理
- 项目推荐
- 招标公告管理

## 快速开始

### 本地运行

直接在浏览器中打开任意 HTML 文件即可，或使用本地服务器：

```bash
# 使用 Python
python3 -m http.server 8000

# 使用 Node.js (需要安装 http-server)
npx http-server -p 8000

# 使用 PHP
php -S localhost:8000
```

然后在浏览器访问 `http://localhost:8000`

## 部署

### 快速部署

运行部署脚本：

```bash
chmod +x deploy.sh
./deploy.sh
```

### 手动部署

详见 [部署指南.md](./部署指南.md)

## 项目结构

```
mock_ai_biaoshu/
├── assets/          # 静态资源（CSS、JS）
├── *.html          # 页面文件
├── deploy.sh       # 部署脚本
└── 部署指南.md      # 详细部署说明
```

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT

