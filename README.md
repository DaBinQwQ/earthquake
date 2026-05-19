# 实时地震预警监测网页 (Real-time EEW Map)

这是一个基于 [Wolfx Open API](https://wolfx.jp/) 构建的高级实时地震预警监测平台。系统集成了高德/OSM/CartoDB 的动态地图底图，全面融合了中国大陆及周边（CENC、JMA、CWA 以及四川/福建/重庆地方局）的地震预警数据，支持实时波纹推演、倒计时动画、定位计算与测算烈度等高级功能。

## 📦 本地开发与运行

项目使用原生 HTML/CSS/JS + Vite 构建，无前端框架依赖，极度轻量。

```bash
# 1. 安装依赖
npm install

# 2. 启动本地开发服务器
npm run dev

# 3. 编译打包 (输出到 /dist 目录)
npm run build
```

---

## 🚀 部署指南 (Deployment Guide)

本项目是一个**纯前端静态网页 (Static SPA)**。打包后只需要将 `dist` 目录下的所有文件放置在任何能够提供静态 Web 托管服务的环境中即可，无需配置后端或数据库。

### 方式一：传统 Nginx 部署

如果你有一台普通的 Linux 服务器并安装了 Nginx：

1. 将 `dist` 目录上传到服务器（例如 `/var/www/earthquake`）。
2. 在 Nginx 配置文件 `/etc/nginx/conf.d/earthquake.conf` 中添加：

```nginx
server {
    listen 80;
    server_name eew.yourdomain.com;
    
    # 强制重定向至 HTTPS (配置证书后)
    
    location / {
        root /var/www/earthquake;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```
3. 重启 Nginx: `systemctl restart nginx`。

### 方式二：使用 Serverless 平台 (Vercel / Netlify / Cloudflare Pages)

这是最简单、最免费的面向公网展示的方式，自带免费的全球 CDN 和 HTTPS 证书。

**以 Vercel 为例：**
1. 将本地代码上传至 GitHub 仓库。
2. 登录 [Vercel](https://vercel.com/)，点击 "Add New Project"。
3. 导入你的 GitHub 仓库。
4. "Framework Preset" 选 `Vite`（Vercel 会自动识别并填充 `npm run build` 和 `dist`）。
5. 点击 Deploy，等待数十秒即可获得免费在线可用的 HTTPS 域名。

### 方式四：使用 Docker 部署

如果你更倾向于使用容器化部署：

你可以写一个极其简单的 Dockerfile：
```dockerfile
# 阶段 1：编译
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# 阶段 2：Nginx 部署
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

运行：
```bash
docker build -t earthquake-eew-map .
docker run -d -p 8080:80 earthquake-eew-map
```
访问服务器的 `http://IP:8080` 即可。
