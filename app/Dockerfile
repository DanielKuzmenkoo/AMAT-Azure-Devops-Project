# ---- Build stage: install deps into an isolated virtualenv ----
# Build on Alpine (musl) too, so pip resolves musllinux wheels that are ABI-
# compatible with the Alpine runtime below. (Building on glibc/-slim here and
# copying the venv into Alpine breaks at import: the compiled .so files —
# pydantic_core, uvloop, cryptography, ... — are glibc-linked and musl can't
# load them.) build-base/libffi-dev are a safety net so any package without a
# prebuilt musllinux wheel can compile; they stay in this discarded stage.
FROM python:3.12-alpine AS build

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

RUN apk add --no-cache build-base libffi-dev

# Self-contained venv so we can copy just /opt/venv into the runtime image.
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Only runtime deps (not requirements-dev.txt). Copy first for layer caching.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---- Runtime stage: minimal Alpine image with just the venv + app ----
FROM python:3.12-alpine AS runtime

# Keep Python output unbuffered and skip .pyc files in the container.
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /app

# Dedicated non-root user (Alpine uses addgroup/adduser, not useradd).
RUN addgroup -S appuser && adduser -S -G appuser appuser

# Bring in the pre-built virtualenv and the application source, owned by appuser.
COPY --from=build --chown=appuser:appuser /opt/venv /opt/venv
COPY --chown=appuser:appuser src ./src

USER appuser

EXPOSE 8000

# Container healthcheck hits the API's health endpoint (uses the venv python on PATH).
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/api/health').status==200 else 1)"

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
