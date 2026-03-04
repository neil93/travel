# Docker 初學者完整入門指南：從零到站台部署

> 適合對象：完全沒用過 Docker 的開發者  
> 目標：能夠完成一個含 Nginx + 後端應用的站台部署與基本設定

---

## Executive Summary

Docker 是一個容器化平台，讓你把應用程式及所有相依套件打包成一個「容器（Container）」，確保在任何機器上都能一致地運行，解決「在我的電腦可以跑，上線卻壞了」的問題。初學者的最短學習路徑是：安裝 Docker → 理解 4 個核心概念（Image、Container、Volume、Network）→ 撰寫 Dockerfile → 用 Docker Compose 組合多服務 → 部署到伺服器並設定 Nginx 反向代理與 HTTPS。整個流程最快可在一個下午內完成第一個站台的本機部署，再用一天完成線上部署。

---

## 目錄

1. [為什麼要學 Docker？](#為什麼要學-docker)
2. [安裝 Docker](#安裝-docker)
3. [四大核心概念](#四大核心概念)
4. [常用指令速查表](#常用指令速查表)
5. [撰寫 Dockerfile](#撰寫-dockerfile)
6. [Docker Compose 多服務編排](#docker-compose-多服務編排)
7. [完整站台部署範例（Node.js + Nginx）](#完整站台部署範例)
8. [環境變數與機敏資料管理](#環境變數與機敏資料管理)
9. [部署到雲端伺服器](#部署到雲端伺服器)
10. [HTTPS 設定（Let's Encrypt）](#https-設定)
11. [Dockerfile 最佳實踐](#dockerfile-最佳實踐)
12. [Docker Hub 與 Image Registry](#docker-hub-與-image-registry)
13. [學習資源](#學習資源)
14. [Confidence Assessment](#confidence-assessment)
15. [Footnotes](#footnotes)

---

## 為什麼要學 Docker？

| 問題（沒有 Docker）| 解決方案（有 Docker）|
|---|---|
| 「在我電腦可以跑！」| 容器保證環境一致性[^1] |
| 安裝各種版本的 Node/Python 衝突 | 每個容器獨立隔離 |
| 部署需要手動設定伺服器 | docker-compose up 一鍵啟動 |
| 測試環境與正式環境不同 | 同一個 Image 在哪裡都一樣 |
| 微服務架構管理複雜 | Compose 管理多個服務 |

---

## 安裝 Docker

### Windows / macOS（推薦新手）

1. 前往 [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) 下載 **Docker Desktop**
2. 執行安裝程式，完成後啟動 Docker Desktop
3. 確認右下角出現鯨魚圖示 🐋，表示 Docker 正在執行

驗證安裝：
```bash
docker --version
# Docker version 25.x.x, build xxxxx

docker run hello-world
# 看到 "Hello from Docker!" 表示成功
```

### Linux（Ubuntu/Debian）

```bash
# 更新套件清單
sudo apt-get update

# 安裝必要依賴
sudo apt-get install -y ca-certificates curl gnupg

# 加入 Docker 官方 GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 加入 Docker 套件來源
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 安裝 Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# 讓目前使用者可以不用 sudo 執行 docker
sudo usermod -aG docker $USER
newgrp docker

# 驗證
docker --version
```

---

## 四大核心概念

理解這四個概念，你就掌握了 Docker 90% 的精髓。

### 1. 🖼️ Image（映像檔）

**類比**：Image 就像「食譜」或「安裝光碟」。它是唯讀的模板，包含了運行應用所需的所有東西（作業系統層、程式碼、套件、環境設定）。

- 只讀（Read-only）
- 分層結構，每一層可被快取，節省空間
- 可以從 Docker Hub 下載現成的（如 `nginx`, `mysql`, `node`）
- 也可以用 `Dockerfile` 自己建立

```bash
docker pull nginx:alpine        # 從 Docker Hub 拉取 nginx 映像
docker images                   # 列出本機所有映像
docker rmi nginx:alpine         # 刪除映像
```

### 2. 📦 Container（容器）

**類比**：Container 是用 Image「食譜」做出來的「料理」，是真正在執行的程序。同一個 Image 可以同時啟動多個 Container，每個 Container 獨立運行、互不干擾。

- 可讀寫（在 Image 基礎上加一層可寫層）
- 啟動快速（秒級）
- 刪除容器不會影響 Image
- 容器本身是短暫的，資料會隨容器消失（除非用 Volume）

```bash
docker run -d -p 8080:80 --name my-nginx nginx:alpine
# -d：背景執行
# -p 8080:80：把主機的 8080 port 對應到容器的 80 port
# --name my-nginx：給容器取名

docker ps                       # 查看運行中的容器
docker ps -a                    # 查看所有容器（含已停止的）
docker stop my-nginx            # 停止容器
docker rm my-nginx              # 刪除容器
docker exec -it my-nginx sh     # 進入容器的 shell
```

### 3. 💾 Volume（資料卷）

**類比**：Volume 像是「外掛硬碟」。因為容器刪除後資料就消失，如果需要資料持久化（如資料庫、上傳的檔案、Log），就要用 Volume。

- 獨立於容器生命週期
- 可在多個容器間共享
- 資料存在主機磁碟，容器刪除不影響資料

```bash
docker volume create mydata              # 建立 volume
docker volume ls                         # 列出所有 volume

# 掛載 volume 到容器
docker run -v mydata:/var/lib/mysql mysql:8

# 掛載主機目錄到容器（Bind Mount）
docker run -v /host/path:/container/path nginx
# 或使用相對路徑
docker run -v $(pwd)/data:/data nginx

docker volume prune                      # 清理未使用的 volume
```

### 4. 🌐 Network（網路）

**類比**：Network 決定「哪些容器可以互相溝通」。預設情況下，同一個 Docker Compose 的容器都在同一個網路，可用服務名稱直接溝通（不需要知道 IP）。

| 網路類型 | 說明 | 使用時機 |
|---|---|---|
| `bridge`（預設）| 虛擬橋接網路，容器間可互通 | 大多數場景 |
| `host` | 共用主機網路，效能最高 | 需要極高效能時 |
| `none` | 完全隔離，無網路 | 安全性極高的場景 |
| 自訂網路 | 容器間用服務名稱互通 | Docker Compose 推薦用法 |

```bash
docker network ls                        # 查看所有網路
docker network create mynet              # 建立自訂網路
docker run --network mynet nginx         # 指定網路運行容器
```

---

## 常用指令速查表

### 映像（Image）指令

```bash
docker pull <image:tag>          # 拉取映像
docker build -t <name:tag> .     # 從 Dockerfile 建立映像
docker images                    # 列出本機映像
docker rmi <image_id>            # 刪除映像
docker tag <id> <repo:tag>       # 標記映像
docker push <repo:tag>           # 推送到 Registry
docker history <image>           # 查看映像層歷史
docker image prune               # 清理未使用的映像
```

### 容器（Container）指令

```bash
docker run -d -p <host:container> --name <name> <image>  # 啟動容器
docker ps                        # 查看運行中的容器
docker ps -a                     # 查看所有容器
docker start <container>         # 啟動已停止的容器
docker stop <container>          # 停止容器
docker restart <container>       # 重啟容器
docker rm <container>            # 刪除容器
docker rm -f <container>         # 強制刪除運行中的容器
docker logs <container>          # 查看容器 log
docker logs -f <container>       # 即時追蹤 log
docker exec -it <container> sh   # 進入容器 shell
docker inspect <container>       # 查看容器詳細資訊
docker stats                     # 查看容器資源使用
docker cp <container>:/path .    # 從容器複製檔案
```

### 系統清理指令

```bash
docker system df                 # 查看磁碟使用
docker system prune -a           # 清理所有未使用的資源（慎用！）
docker container prune           # 清理所有停止的容器
docker volume prune              # 清理未使用的 volume
```

### Docker Compose 指令

```bash
docker compose up -d             # 背景啟動所有服務
docker compose up --build -d     # 重新建立 image 後啟動
docker compose down              # 停止並移除所有容器
docker compose down -v           # 同時移除 volume
docker compose ps                # 查看服務狀態
docker compose logs -f           # 即時追蹤 log
docker compose exec <svc> sh     # 進入服務的 shell
docker compose restart <svc>     # 重啟特定服務
```

---

## 撰寫 Dockerfile

`Dockerfile` 是定義如何建立你的 Image 的指令檔。

### Dockerfile 指令對照表

| 指令 | 說明 | 範例 |
|---|---|---|
| `FROM` | 指定基礎 Image | `FROM node:20-alpine` |
| `WORKDIR` | 設定工作目錄 | `WORKDIR /app` |
| `COPY` | 複製檔案到容器 | `COPY . .` |
| `RUN` | 建置時執行指令 | `RUN npm install` |
| `ENV` | 設定環境變數 | `ENV PORT=3000` |
| `EXPOSE` | 聲明容器監聽的 port | `EXPOSE 3000` |
| `CMD` | 容器啟動時執行的指令 | `CMD ["node", "index.js"]` |
| `ENTRYPOINT` | 容器入口點 | `ENTRYPOINT ["npm"]` |
| `ARG` | 建置時的變數 | `ARG NODE_ENV=production` |
| `VOLUME` | 聲明 Volume 掛載點 | `VOLUME /data` |

### 範例：靜態網站（Nginx）

```dockerfile
FROM nginx:alpine
COPY ./dist /usr/share/nginx/html
EXPOSE 80
```

### 範例：Node.js 應用

```dockerfile
FROM node:20-alpine

# 設定工作目錄
WORKDIR /app

# 先複製 package.json（利用快取機制）
COPY package*.json ./

# 安裝相依套件
RUN npm ci --only=production

# 複製其餘程式碼
COPY . .

# 暴露 port
EXPOSE 3000

# 啟動指令
CMD ["node", "index.js"]
```

### .dockerignore 檔案（重要！）

就像 `.gitignore`，告訴 Docker 哪些檔案不要加入 build context：

```
node_modules
npm-debug.log
.git
.env
.DS_Store
dist
coverage
```

---

## Docker Compose 多服務編排

`docker-compose.yml`（或 `compose.yml`）讓你用一個設定檔定義和管理多個服務。

### 基本結構

```yaml
# compose.yml
services:
  服務名稱:
    image: 使用現成的映像
    # 或
    build: ./目錄  # 從 Dockerfile 建立

    ports:
      - "主機 port:容器 port"
    
    volumes:
      - volume名稱:容器路徑
      - ./主機路徑:容器路徑  # Bind mount
    
    environment:
      - KEY=VALUE
    
    env_file:
      - .env
    
    depends_on:
      - 其他服務名稱
    
    networks:
      - 自訂網路名稱
    
    restart: always  # always | on-failure | unless-stopped

volumes:
  volume名稱:  # 宣告 volume

networks:
  自訂網路名稱:  # 宣告網路
```

### 範例：完整 Web App（前端 + 後端 + 資料庫）

```yaml
# compose.yml
services:
  # Nginx 前端代理
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - backend
    networks:
      - app-network
    restart: unless-stopped

  # Node.js 後端
  backend:
    build: ./backend
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
    env_file:
      - .env
    depends_on:
      - db
    networks:
      - app-network
    restart: unless-stopped

  # PostgreSQL 資料庫
  db:
    image: postgres:16-alpine
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    networks:
      - app-network
    restart: unless-stopped

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

---

## 完整站台部署範例

以下是一個完整的 **Node.js + Nginx** 站台部署範例，包含所有必要檔案。

### 目錄結構

```
myproject/
├── compose.yml
├── .env
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── index.js
└── nginx/
    └── nginx.conf
```

### backend/index.js

```javascript
const http = require('http');
const PORT = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ message: 'Hello from Docker!', env: process.env.NODE_ENV }));
});

server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### backend/package.json

```json
{
  "name": "backend",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js"
  }
}
```

### backend/Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### nginx/nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;

    # 靜態檔案（可選）
    location /static/ {
        alias /usr/share/nginx/html/;
    }

    # API 反向代理到後端服務
    location / {
        proxy_pass http://backend:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### compose.yml

```yaml
services:
  backend:
    build: ./backend
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
    env_file:
      - .env
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - backend
    restart: unless-stopped
```

### 啟動步驟

```bash
# 1. 進入專案目錄
cd myproject

# 2. 啟動所有服務（-d 表示背景執行）
docker compose up --build -d

# 3. 確認服務狀態
docker compose ps

# 4. 查看 log
docker compose logs -f

# 5. 測試
curl http://localhost
# 應顯示：{"message":"Hello from Docker!","env":"production"}

# 6. 停止服務
docker compose down
```

---

## 環境變數與機敏資料管理

### .env 檔案（開發環境用）

```bash
# .env
NODE_ENV=production
DB_PASSWORD=mysecretpassword
API_KEY=your-api-key-here
PORT=3000
```

在 `compose.yml` 中使用：
```yaml
services:
  backend:
    env_file:
      - .env
    # 或直接引用特定變數：
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
```

> ⚠️ **重要**：`.env` 絕對不能提交到 Git！請在 `.gitignore` 加入 `.env`。
> 可以提供 `.env.example` 給其他開發者參考需要哪些變數。

### 安全等級對照

| 方式 | 安全等級 | 適合場景 |
|---|---|---|
| `.env` 檔案 | 低 | 本機開發 |
| 環境變數 | 中 | 非機敏設定 |
| Docker Secrets | 高 | 正式環境密碼/Token |
| AWS/GCP/Azure Secret Manager | 極高 | 企業級正式環境 |

### Docker Secrets（正式環境推薦）[^2]

```bash
# 建立 secret
echo "mysecretpassword" | docker secret create db_password -

# 在 compose.yml 使用（需要 Docker Swarm 模式）
```

```yaml
services:
  db:
    image: postgres:16
    secrets:
      - db_password
    environment:
      - POSTGRES_PASSWORD_FILE=/run/secrets/db_password

secrets:
  db_password:
    external: true
```

---

## 部署到雲端伺服器

### 步驟一：取得 VPS

推薦服務商（適合初學者）：
- [DigitalOcean Droplet](https://www.digitalocean.com)（最便宜方案 $4/月起）
- [Vultr](https://www.vultr.com)
- [Linode/Akamai](https://www.linode.com)
- [AWS EC2 Free Tier](https://aws.amazon.com/free/)（新手免費一年）

### 步驟二：在伺服器安裝 Docker

```bash
# SSH 登入伺服器
ssh root@your-server-ip

# 一鍵安裝 Docker（Ubuntu）
curl -fsSL https://get.docker.com | sh

# 安裝 Docker Compose plugin
sudo apt-get install docker-compose-plugin

# 驗證
docker --version
docker compose version
```

### 步驟三：上傳專案

**方法 A：用 Git（推薦）**
```bash
# 在伺服器上 clone 你的 repo
git clone https://github.com/yourusername/myproject.git
cd myproject

# 建立 .env 檔（手動輸入機敏資料）
nano .env
```

**方法 B：用 SCP 上傳**
```bash
# 從本機上傳（在本機執行）
scp -r ./myproject root@your-server-ip:/opt/myproject
```

### 步驟四：啟動服務

```bash
cd /opt/myproject
docker compose up --build -d

# 確認服務運行
docker compose ps
curl http://localhost
```

### 步驟五：設定防火牆

```bash
# 開放 HTTP 和 HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp  # SSH（重要！不然會鎖定自己）
sudo ufw enable
```

### 步驟六：設定網域

在你的 DNS 服務商（如 Cloudflare、GoDaddy），設定 A Record：
```
@ → your-server-ip
www → your-server-ip
```

---

## HTTPS 設定

### 使用 Certbot + Nginx（方法 A：手動）[^3]

```bash
# 在伺服器安裝 Certbot
sudo apt-get install certbot python3-certbot-nginx

# 申請憑證（需要先設好網域）
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# 測試自動更新
sudo certbot renew --dry-run
```

### 使用 Docker Compose + Certbot（方法 B：Docker 化）[^4]

```yaml
# compose.yml（含 HTTPS）
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d:ro
      - ./certbot/www:/var/www/certbot:ro
      - ./certbot/conf:/etc/letsencrypt:ro
    depends_on:
      - backend

  certbot:
    image: certbot/certbot
    volumes:
      - ./certbot/www:/var/www/certbot:rw
      - ./certbot/conf:/etc/letsencrypt:rw

  backend:
    build: ./backend
    expose:
      - "3000"
```

### nginx.conf（支援 HTTP + HTTPS）

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Let's Encrypt 驗證路徑
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # 其他流量重導到 HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # 安全性標頭
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://backend:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 使用 Traefik（方法 C：自動化，適合進階用）[^5]

Traefik 是 Docker 原生的反向代理，可自動偵測容器並申請 SSL：

```yaml
services:
  traefik:
    image: traefik:v3
    command:
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.myresolver.acme.httpchallenge=true"
      - "--certificatesresolvers.myresolver.acme.email=you@email.com"
      - "--certificatesresolvers.myresolver.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./letsencrypt:/letsencrypt

  backend:
    build: ./backend
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.backend.rule=Host(`yourdomain.com`)"
      - "traefik.http.routers.backend.entrypoints=websecure"
      - "traefik.http.routers.backend.tls.certresolver=myresolver"
```

---

## Dockerfile 最佳實踐

### Multi-Stage Build（多階段建置）[^6]

多階段建置可以大幅縮小最終 Image 大小，是正式環境的必備技巧：

```dockerfile
# 第一階段：建置（包含所有開發工具）
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# 第二階段：執行（只包含需要的檔案）
FROM node:20-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
# 使用非 root 使用者（安全！）
USER node
CMD ["node", "dist/index.js"]
```

**效果**：從 1.2GB 縮小到 < 20MB。

### 最佳化原則

```dockerfile
# ✅ 好的寫法：利用快取機制，先 COPY 設定檔
COPY package*.json ./
RUN npm ci
COPY . .

# ❌ 不好的寫法：每次程式碼改變都要重新 npm install
COPY . .
RUN npm install


# ✅ 使用 alpine 或 slim 作為基礎 Image
FROM node:20-alpine

# ❌ 基礎 Image 太大
FROM ubuntu:latest
RUN apt-get install nodejs npm


# ✅ 合併 RUN 指令，減少層數
RUN apt-get update && apt-get install -y \
    gcc \
    make \
 && rm -rf /var/lib/apt/lists/*

# ✅ 使用非 root 使用者
USER node

# ✅ 指定精確的版本，不要用 latest
FROM node:20.10.0-alpine
```

### 安全性清單

- [ ] 使用精確版本 tag，不用 `latest`
- [ ] 使用 multi-stage build
- [ ] 不以 root 使用者執行（`USER node`）
- [ ] 建立 `.dockerignore` 排除 `.env`, `node_modules`, `.git`
- [ ] 機敏資料用 Docker Secrets，不要寫在 `ENV`
- [ ] 定期重建 Image 以獲取安全更新

---

## Docker Hub 與 Image Registry

### 使用 Docker Hub（公開/私有 Repository）[^7]

```bash
# 1. 登入 Docker Hub
docker login
# 輸入 Docker Hub 帳號和密碼

# 2. 建立並標記你的 Image
docker build -t myapp:1.0 .
docker tag myapp:1.0 yourusername/myapp:1.0
docker tag myapp:1.0 yourusername/myapp:latest

# 3. 推送到 Docker Hub
docker push yourusername/myapp:1.0
docker push yourusername/myapp:latest

# 4. 在任何機器上拉取並執行
docker pull yourusername/myapp:latest
docker run -d -p 80:3000 yourusername/myapp:latest
```

### 架設私有 Registry（企業內部用）

```bash
# 啟動私有 Registry 服務
docker run -d -p 5000:5000 --name registry registry:2

# 推送 Image 到私有 Registry
docker tag myapp:1.0 localhost:5000/myapp:1.0
docker push localhost:5000/myapp:1.0

# 從私有 Registry 拉取
docker pull localhost:5000/myapp:1.0
```

---

## Docker 概念架構圖

```
┌─────────────────────────────────────────────────────────┐
│                     Docker Host（主機）                   │
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │   Container │    │   Container │    │   Container │  │
│  │   (nginx)   │    │  (backend)  │    │    (db)     │  │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘  │
│         │                  │                  │         │
│  ───────────────── Docker Network ──────────────────    │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │                  Docker Images                   │   │
│  │   nginx:alpine  node:20-alpine  postgres:16      │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │                  Docker Volumes                  │   │
│  │          postgres-data    uploads-data           │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
         ↕ port 80/443
┌─────────────────────┐
│   外部使用者瀏覽器   │
└─────────────────────┘
```

---

## 學習資源

### 官方文件（最權威）
- [Docker 官方文件](https://docs.docker.com/get-started/) — 互動式入門教學
- [Docker Hub](https://hub.docker.com) — 搜尋現成的 Image

### 中文學習資源
- [Docker — 從入門到實踐](https://docker-practice.github.io/zh-cn/) — 免費中文電子書，非常完整[^8]
- [菜鳥教程 Docker 入門](https://www.runoob.com/docker/docker-intro.html) — 快速上手[^9]
- [akebee.com Docker 常用指令筆記](https://akebee.com/docker-tutorial/) — 台灣繁體中文[^10]

### 英文教學（深入學習）
- [DataCamp Docker Tutorial](https://www.datacamp.com/tutorial/docker-tutorial) — 實作導向
- [Hostinger Docker Tutorial](https://www.hostinger.com/tutorials/docker-tutorial) — 完整從安裝到部署
- [GeeksforGeeks 30 Days of Docker](https://www.geeksforgeeks.org/devops/30-days-of-docker/) — 30 天系統性學習

### 進階主題（學完基礎後）
- [Kubernetes](https://kubernetes.io/docs/tutorials/) — 大規模容器編排
- [GitHub Actions + Docker CI/CD](https://docs.github.com/en/actions) — 自動化部署
- [Traefik 反向代理](https://doc.traefik.io/traefik/) — Docker 原生反向代理

---

## 新手常見問題 FAQ

**Q: `docker run` 和 `docker compose up` 差在哪？**  
A: `docker run` 啟動單一容器；`docker compose up` 根據 `compose.yml` 同時啟動多個服務，並自動設定網路和 Volume。實際開發一定用 Compose。

**Q: Container 重啟後資料消失？**  
A: 因為 Container 是短暫的。需要持久化的資料（資料庫、上傳檔案）必須用 Volume 掛載。

**Q: `docker compose down` 後資料還在嗎？**  
A: Named Volume 的資料還在；若加 `-v` 參數（`docker compose down -v`）才會刪除 Volume。

**Q: Image 和 Container 的差別？**  
A: Image 是靜態模板（食譜），Container 是從 Image 啟動的執行實例（料理）。同一個 Image 可以啟動多個 Container。

**Q: Port mapping `-p 8080:80` 意思？**  
A: 左邊是主機的 port，右邊是容器內的 port。瀏覽 `http://localhost:8080` 會連到容器的 `80` port。

**Q: 如何讓容器開機後自動啟動？**  
A: 在 `compose.yml` 加上 `restart: unless-stopped`，或 `restart: always`（即使手動停止也會重啟）。

---

## Confidence Assessment

| 主題 | 信心等級 | 備注 |
|---|---|---|
| Docker 核心概念 | ✅ 高 | 已通過多個官方和社群資源驗證 |
| 安裝步驟 | ✅ 高 | 基於官方文件 |
| Dockerfile 寫法 | ✅ 高 | 業界通用標準 |
| Docker Compose 語法 | ✅ 高 | 官方文件驗證 |
| Nginx 反向代理設定 | ✅ 高 | 廣泛的社群範例驗證 |
| Let's Encrypt 設定 | ✅ 高 | 多個實作教學驗證 |
| Traefik 進階設定 | ⚠️ 中 | 功能隨版本有所變化 |
| Cloud VPS 定價 | ⚠️ 中 | 可能隨時間變動 |

---

## Footnotes

[^1]: Docker 解決環境一致性問題 — [Docker for Beginners: A Practical Guide to Containers](https://www.datacamp.com/tutorial/docker-tutorial)

[^2]: Docker Secrets 管理 — [4 Ways to Securely Store & Manage Secrets in Docker](https://blog.gitguardian.com/how-to-handle-secrets-in-docker/) & [Docker secrets: A guide to secure container secrets management](https://www.wiz.io/academy/container-security/docker-secrets)

[^3]: Certbot + Nginx SSL 設定 — [How To Secure a Containerized Node.js Application with Nginx, Let's Encrypt, and Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-secure-a-containerized-node-js-application-with-nginx-let-s-encrypt-and-docker-compose)

[^4]: Docker Compose + Certbot — [Setup SSL with Certbot + Nginx in a Dockerized App](https://dev.to/marrouchi/the-challenge-about-ssl-in-docker-containers-no-one-talks-about-32gh)

[^5]: Traefik 自動 SSL — [Ultimate Traefik v3 Docker Compose Guide [2024]](https://www.simplehomelab.com/traefik-v3-docker-compose-guide-2024/)

[^6]: Multi-Stage Builds 最佳實踐 — [Docker Best Practices](https://docs.docker.com/build/building/best-practices/) & [Docker Best Practices: Multi-stage Builds, Optimization, and Security](https://devseatit.com/guides/docker-best-practices/)

[^7]: Docker Hub 推送拉取教學 — [Docker Push Image to Docker Hub and Private Registry](https://cyberpanel.net/blog/docker-push-image-to-registry)

[^8]: Docker — 從入門到實踐（中文電子書）— [https://docker-practice.github.io/zh-cn/](https://docker-practice.github.io/zh-cn/)

[^9]: 菜鳥教程 Docker 基礎概念 — [https://www.runoob.com/docker/docker-intro.html](https://www.runoob.com/docker/docker-intro.html)

[^10]: Docker 常用指令筆記（繁體中文）— [https://akebee.com/docker-tutorial/](https://akebee.com/docker-tutorial/)

[^11]: Nginx + Node.js Docker Compose 完整範例 — [How to use Nginx with Docker Compose effectively with examples](https://geshan.com.np/blog/2024/03/nginx-docker-compose/)

[^12]: Docker 核心概念總結 — [JavaGuide Docker核心概念總結](https://javaguide.cn/tools/docker/docker-intro.html)

---

*報告生成時間：2026-03-04*  
*適用 Docker 版本：25.x 以上*
