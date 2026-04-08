# OcRouter + Sub2API 部署指南

## 项目结构

```
app/
├── src/                    # 前端代码 (OcRouter React)
├── backend/                # 后端代码 (Sub2API Go)
├── deploy/                 # 部署配置
├── docker-compose.yml      # Docker 编排
├── Dockerfile.frontend     # 前端 Dockerfile
├── nginx.conf              # Nginx 配置
└── .env.example            # 环境变量示例
```

## 快速部署

### 1. 准备环境

确保已安装：
- Docker
- Docker Compose

### 2. 配置环境变量

```bash
cp .env.example .env
# 编辑 .env 文件，设置 ADMIN_KEY
```

### 3. 启动服务

```bash
docker-compose up -d
```

### 4. 访问服务

- 前端: http://localhost:3000
- 后端 API: http://localhost:8080
- 管理面板: http://localhost:8080/admin

## 生产环境部署

### 使用 Caddy 反向代理

1. 配置 Caddyfile
2. 设置域名解析
3. 自动 HTTPS

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 后端 API 说明

Sub2API 提供以下 API：

- `POST /v1/chat/completions` - OpenAI 兼容的聊天接口
- `GET /api/models` - 获取模型列表
- `POST /api/admin/*` - 管理接口（需要 ADMIN_KEY）

## 管理面板

访问 `/admin` 路径，使用 `ADMIN_KEY` 登录管理面板。

## 数据持久化

数据库文件保存在 `./data/sub2api.db`，建议定期备份。

## 更新

```bash
# 拉取最新代码
git pull

# 重新构建
docker-compose down
docker-compose up -d --build
```
