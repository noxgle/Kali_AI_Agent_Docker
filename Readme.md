[![Kali AI Agent Docker Container](https://img.youtube.com/vi/nvP8HA_LTek/0.jpg)](https://youtu.be/nvP8HA_LTek)

# Kali AI Agent Docker Container

This project provides a Docker container for Kali Linux with SSH access, allowing secure remote connections for penetration testing and security research. The container includes the **ONE** terminal-based AI agent ([noxgle/one](https://github.com/noxgle/one)), providing enhanced AI-assisted interaction within the terminal environment.

## Features

- **Kali Linux Rolling** — latest security tools pre-installed (nmap, sqlmap, hydra, gobuster, etc.)
- **ONE AI Agent** — v0.1.162, with headless, TUI, and REPL modes
- **MCP Web-DeepSearch** — integrated web search capability
- **SSH Access** — remote connection on port 2222
- **Persistent Config** — host-mounted `one-config` and `workspace` directories
- **Privileged Mode** — required for Kali tooling (e.g., network scanning)

## Quick Start (Pre-built Image)

Pull and run the pre-built image directly from GitHub Container Registry:

```bash
docker pull ghcr.io/noxgle/kali_ai_agent_docker:main

docker run -d \
  --name kali-ssh-container \
  --restart unless-stopped \
  --privileged \
  -p 2222:22 \
  ghcr.io/noxgle/kali_ai_agent_docker:main
```

Connect via SSH:
```bash
ssh root@localhost -p 2222
# Password: 123456
```

## Local Build & Run

Clone the repository and build locally:

```bash
git clone https://github.com/noxgle/Kali_AI_Agent_Docker.git
cd Kali_AI_Agent_Docker

# Create config directories (required for volume mounts)
mkdir -p one-config workspace

# Build and run
docker-compose up -d --build
```

Connect via SSH:
```bash
ssh root@localhost -p 2222
# Password: 123456
```

## Configuration

### API Keys

ONE requires an API key for AI providers. Pass it via environment variables:

```bash
# With OpenAI
docker run -d \
  --name kali-ssh-container \
  --restart unless-stopped \
  --privileged \
  -p 2222:22 \
  -e OPENAI_API_KEY=sk-your-key-here \
  ghcr.io/noxgle/kali_ai_agent_docker:main

# With Anthropic
docker run -d \
  --name kali-ssh-container \
  --restart unless-stopped \
  --privileged \
  -p 2222:22 \
  -e ANTHROPIC_API_KEY=sk-ant-your-key-here \
  ghcr.io/noxgle/kali_ai_agent_docker:main

# With Gemini
docker run -d \
  --name kali-ssh-container \
  --restart unless-stopped \
  --privileged \
  -p 2222:22 \
  -e GEMINI_API_KEY=your-gemini-key-here \
  ghcr.io/noxgle/kali_ai_agent_docker:main
```

Supported providers: **OpenAI**, **Anthropic**, **Gemini**, **Ollama** (local), **llama.cpp** (local).

### Local Models

For local models (Ollama/llama.cpp), set the URL via environment variable:

```bash
# Ollama
docker run -d -e OLLAMA_BASE_URL=http://host-ip:11434/v1 ...

# llama.cpp
docker run -d -e LLAMA_CPP_BASE_URL=http://host-ip:8080 ...
```

### Persistent Configuration

The container uses host-mounted volumes for persistent configuration:

- `./one-config` → `/root/.config/one` — ONE settings, sessions, skills
- `./workspace` → `/root/workspace` — working directory

Create these directories before running:
```bash
mkdir -p one-config workspace
```

Configure ONE by editing `one-config/settings.json`:
```json
{
  "tools": { "approval": false },
  "subagents": { "enabled": false },
  "mcpServers": {
    "web-deepsearch": {
      "command": "/usr/local/bin/web-deepsearch-mcp",
      "args": [],
      "enabled": true
    }
  },
  "defaultProvider": "ollama",
  "defaultModel": "local"
}
```

## Usage Examples

After connecting via SSH, use ONE in different modes:

```bash
# Interactive REPL mode
one

# TUI (Textual UI) mode
one --mode tui

# Headless one-shot task execution
one run "summarize this repository"

# Headless with JSON output
one run "fix failing tests" --json
```

For more options, run `one --help` or `one --help --mode tui`.

## SSH Details

| Setting | Value |
|---|---|
| Username | `root` |
| Password | `123456` |
| Port | `22` (mapped to host `2222`) |

```bash
ssh root@localhost -p 2222
ssh root@<host-ip> -p 2222
```

**Note:** The default SSH password `123456` is for development/testing purposes. For production use, consider changing the password after first login.

## Available Kali Tools

The image includes `kali-linux-headless`, which provides tools such as:
- **nmap** — network discovery and security auditing
- **sqlmap** — SQL injection testing
- **hydra** — password cracking
- **gobuster** — directory/file brute-forcing
- And many more Kali security tools

## Docker Compose

Full `docker-compose.yml` configuration:

```yaml
version: '3.8'
services:
  kali-ssh:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "2222:22"
    container_name: kali-ssh-container
    restart: unless-stopped
    privileged: true
    volumes:
      - ./one-config:/root/.config/one
      - ./workspace:/root/workspace
    working_dir: /root/workspace
```

## CI/CD

The project uses GitHub Actions for automated builds and deployments:

- **Build:** On push to `main`, PRs, weekly schedule, and `workflow_dispatch`
- **Deploy:** Pushes to `ghcr.io/noxgle/kali_ai_agent_docker` with `latest` tag
- **Release:** On `v*.*.*` tags, creates GitHub release and pushes tagged images

## Gotchas

- **Privileged mode** (`privileged: true`) is required for Kali tooling but increases the attack surface.
- **No API key** — container starts with a warning if no API key is configured.
- **Volume permissions** — the entrypoint automatically fixes ownership of mounted volumes to match the host user.
- **`.gitignore`** — `one-config/` and `workspace/` are ignored to prevent committing local data.
