# 便捷导航 - 个人导航站

## 项目简介

一个现代化的导航网站项目，提供简洁美观的导航界面和强大的后台管理系统，快速访问常用网站和工具。

## 🛠️ 技术栈
- Vue 3 + Node.js + SQLite 前后端分离架构

## ✨ 主要功能

### 前端功能
- 🏠 **首页导航**：美观的卡片式导航界面
- 🔍 **聚合搜索**：支持 Google、百度、Bing、GitHub、站内搜索
- 📱 **响应式设计**：完美适配桌面端和移动端
- 🎨 **现代化UI**：采用渐变背景和毛玻璃效果
- 🔗 **友情链接**：支持友情链接展示
- 📢 **广告位**：支持左右两侧广告位展示

### 后台管理功能
- 👤 **用户管理**：管理员登录、用户信息管理
- 📋 **栏目管理**：主菜单和子菜单的增删改查
- 🃏 **卡片管理**：导航卡片的增删改查
- 📢 **广告管理**：广告位的增删改查
- 🔗 **友链管理**：友情链接的增删改查
- 📊 **数据统计**：登录时间、IP等统计信息

### 技术特性
- 🔐 **JWT认证**：安全的用户认证机制
- 🗄️ **SQLite数据库**：轻量级数据库，无需额外配置
- 📤 **文件上传**：支持图片上传功能
- 🔍 **搜索功能**：支持站内搜索和外部搜索
- 📱 **移动端适配**：完美的移动端体验

## ⚙️ 环境变量

- `PORT`: 服务器端口号（默认: 3000）
- `ADMIN_USERNAME`: 管理员用户名（默认: admin）
- `ADMIN_PASSWORD`: 管理员密码（默认: 123456）

## 🚀 快速部署 (预构建版本)

### 下载预构建包

```bash
# 下载最新版本
wget https://github.com/eooce/nav-item/releases/latest/download/bianjie-daohang-dist.zip

# 解压
unzip bianjie-daohang-dist.zip
cd bianjie-daohang

# 直接启动 (依赖已预装，无需 npm install)
./start.sh

# 或使用 node 直接启动
node app.js

# 或使用 PM2
pm2 start ecosystem.config.js
```

### 访问地址
- 前端: http://localhost:3000
- 后台: http://localhost:3000/admin
- 默认管理员账号：admin / 123456

## 🐳 Docker 部署

### docker 快速部署
```bash
docker run -d \
  --name bianjie-daohang \
  -p 3000:3000 \
  -v $(pwd)/database:/app/database \
  -v $(pwd)/uploads:/app/uploads \
  -e NODE_ENV=production \
  -e ADMIN_USERNAME=admin \
  -e ADMIN_PASSWORD=123456 \
  eooce/nav-item
```

### docker-compose 部署
```yaml
version: '3'

services:
  bianjie-daohang:
    image: eooce/nav-item
    container_name: bianjie-daohang
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - ADMIN_USERNAME=admin
      - ADMIN_PASSWORD=123456
    volumes:
      - ./database:/app/database
    restart: unless-stopped
```

## 📦 源码部署

```bash
# 克隆项目
git clone https://github.com/eooce/nav-Item.git
cd nav-item

# 安装后端依赖
npm install

# 构建前端
cd web && npm install && npm run build

# 启动服务
cd .. && npm start
```

## 📄 许可证

本项目采用 MIT 许可证

## 👨‍💻 作者

**eooce** - [GitHub](https://github.com/eooce)
