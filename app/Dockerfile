# ---- Build stage: install deps into an isolated virtualenv ----
# Build on glibc (-slim) so pip resolves manylinux wheels that match the slim
# runtime below. We deliberately avoid Alpine/musl: musl lacks glibc's RFC 6724
# address selection, so on hosts with a non-functional IPv6 route (e.g. Azure
# Container Apps, whose interface has an IPv6 address but no IPv6 egress) musl
# attempts the AAAA address for dual-stack hosts and the outbound call stalls
# until timeout. glibc prefers the reachable IPv4 address.
FROM python:3.12-slim AS build

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

# Self-contained venv so we can copy just /opt/venv into the runtime image.
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Only runtime deps (not requirements-dev.txt). Copy first for layer caching.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---- Runtime stage: slim image with just the venv + app ----
FROM python:3.12-slim AS runtime

# Keep Python output unbuffered and skip .pyc files in the container.
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /app

# Dedicated non-root user (Debian slim uses useradd, not Alpine's adduser).
RUN useradd --create-home --user-group appuser

# Bring in the pre-built virtualenv and the application source, owned by appuser.
COPY --from=build --chown=appuser:appuser /opt/venv /opt/venv
COPY --chown=appuser:appuser src ./src

USER appuser

EXPOSE 8000

# Container healthcheck hits the API's health endpoint (uses the venv python on PATH).
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/api/health').status==200 else 1)"

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
