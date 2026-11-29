FROM python:3.11-slim

# 镜像源：默认走阿里云 ECS 内网镜像。
#
# 为什么必须换：python:3.11-slim 是 Debian 镜像，官方源指向 deb.debian.org，
# PyPI 默认指向 pypi.org。国内 ECS 上这两个都走不通（实测 curl 直接超时），
# apt 会一直重试到构建超时（本次实测卡了 20 分钟才失败），pip 同样会挂。
# 阿里云内网镜像 mirrors.cloud.aliyuncs.com 实测 0.02s 可达。
#
# 部署到境外时用 build arg 覆盖回上游官方源：
#   docker compose build --build-arg APT_MIRROR=deb.debian.org \
#                        --build-arg PIP_INDEX_URL=https://pypi.org/simple/
ARG APT_MIRROR=mirrors.cloud.aliyuncs.com
ARG PIP_INDEX_URL=http://mirrors.cloud.aliyuncs.com/pypi/simple/
ARG PIP_TRUSTED_HOST=mirrors.cloud.aliyuncs.com

WORKDIR /app

# System dependencies
RUN for f in /etc/apt/sources.list /etc/apt/sources.list.d/debian.sources; do \
        if [ -f "$f" ]; then sed -i "s|deb.debian.org|${APT_MIRROR}|g" "$f"; fi; \
    done \
 && apt-get update && apt-get install -y --no-install-recommends \
        gcc libpq-dev curl \
    && rm -rf /var/lib/apt/lists/*

# Python dependencies
COPY pyproject.toml ./
RUN pip install --no-cache-dir \
        --index-url "${PIP_INDEX_URL}" \
        --trusted-host "${PIP_TRUSTED_HOST}" \
        .

# Application code
COPY app ./app
COPY alembic ./alembic
COPY alembic.ini ./

# Non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=20s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
