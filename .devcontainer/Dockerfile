# Imagen base oficial
FROM mcr.microsoft.com/devcontainers/python:1-3.11-bookworm

# Variables de entorno seguras
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

# Evitar prompts interactivos
ARG DEBIAN_FRONTEND=noninteractive

# 🔥 FIX CRÍTICO: eliminar repos externos rotos (Yarn, etc.)
RUN rm -f /etc/apt/sources.list.d/*.list || true

# Instalar dependencias del sistema
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        curl \
        git \
        ca-certificates \
        gnupg \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Cambiar a usuario no-root
USER vscode

# PATH correcto para installs --user
ENV PATH="/home/vscode/.local/bin:${PATH}"

# Actualizar herramientas base de Python
RUN python -m pip install --upgrade pip setuptools wheel

# Crear carpeta de trabajo explícita
WORKDIR /workspace

# 🚫 IMPORTANTE: NO instalar requirements en build
# (esto se hace en devcontainer.json)
RUN echo "DevContainer listo - dependencias se instalan en runtime"