# CloudLink Backend

> FastAPI cloud service for Home Assistant device relay

## 🚀 Quick Start

### 本地开发

```bash
# 1. 起依赖服务
docker compose -f docker-compose.dev.yml up -d

# 2. 安装依赖
pip install -e .

# 4. 配置环境
cp .env.example .env.development
# 编辑 .env.development

# 5. 跑迁移
alembic upgrade head

# 6. 启动
uvicorn app.main:app --reload --port 8000
```

打开 http://localhost:8000/docs

### 生产部署

参见 [Phase 3 文档](<../docs/phases/Phase 3- 云端后端部署.md>)

## 📁 目录结构

参见 [Phase 2 文档 §项目骨架](<../docs/phases/Phase 2- 云端后端开发（FastAPI）.md>)

## 🧪 测试

```bash
pytest -v
pytest --cov=app --cov-report=html
```

## 🧪 集成测试

针对已部署 API 的端到端验证（HTTP + WebSocket）。

```bash
# 安装测试依赖（已包含在 pyproject.toml）
pip install httpx websockets

# 运行（默认目标：公网 IP）
python tests/integration/test_api.py

# 自定义地址
python tests/integration/test_api.py http://localhost:8000
```

详细测试覆盖见 `tests/integration/README.md`。

## 🔧 常用命令

```bash
# 创建迁移
alembic revision --autogenerate -m "add new field"

# 应用迁移
alembic upgrade head

# 回滚一步
alembic downgrade -1

# 进入 Python REPL (已加载 app)
python -c "from app.main import app; import IPython; IPython.embed()"

# 查看日志
docker compose logs -f backend
```

## 📡 API

参见 [docs/api/api-reference.md](../docs/api/api-reference.md)（从 OpenAPI 自动生成）
