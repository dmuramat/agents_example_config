FROM ubuntu:24.04

ARG TARGETARCH=arm64

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    ca-certificates \
    openssh-client \
    jq \
    vim \
    python3 \
    python3-pip \
    python3-venv \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# Install Helm
RUN curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Install Claude Code CLI
RUN npm install -g @anthropic-ai/claude-code

# Install Python LSP MCP (stdio-based, runs alongside Claude Code)
RUN pip install --no-cache-dir --break-system-packages \
    python-lsp-server[all] \
    karellen-lsp-mcp

# Install uv and poetry (Python package/dependency managers)
RUN pip install --no-cache-dir --break-system-packages \
    uv \
    poetry

# Install kubectl
RUN curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${TARGETARCH}/kubectl" \
    && install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl \
    && rm kubectl

# Install Terraform
RUN apt-get update && apt-get install -y --no-install-recommends gnupg lsb-release \
    && curl -fsSL https://apt.releases.hashicorp.com/gpg | gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" > /etc/apt/sources.list.d/hashicorp.list \
    && apt-get update && apt-get install -y --no-install-recommends terraform \
    && rm -rf /var/lib/apt/lists/*

# Working directory for agent code
RUN mkdir -p /workspace

# Non-root user
RUN userdel -r ubuntu \
    && useradd -u 1000 -m -s /bin/bash agent \
    && chown agent:agent /workspace
USER agent

WORKDIR /workspace

CMD ["sleep", "infinity"]
