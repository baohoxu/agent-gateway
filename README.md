<h1 align="center">JiuwenSwarm Gateway</h1>

<p align="center">
  <strong>One gateway from every client to the agent — multi-channel access, routing, scheduling</strong>
</p>

<p align="center">
  <a href="README.md">English</a>
  ·
  <a href="README.zh.md">Chinese</a>
  ·
  <a href="docs/local-validation.md">Local Validation</a>
  ·
  <a href="https://gitcode.com/openJiuwen/jiuwenswarm">JiuwenSwarm</a>
</p>

<p align="center">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-Apache--2.0-green.svg" alt="License" />
  </a>
  <img src="https://img.shields.io/badge/python-%E2%89%A53.11-blue.svg" alt="Python Version" />
  <img src="https://img.shields.io/badge/os-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg" alt="OS Support" />
</p>

**JiuwenSwarm Gateway** is the gateway process of JiuwenSwarm's split deployment (Gateway + AgentServer). It sits between user-facing channels and the AgentServer: it accepts connections from the Web UI, TUI, ACP clients and IM platforms, routes requests to the AgentServer over a single WebSocket (E2A protocol), and owns the cross-session services — scheduled tasks, heartbeat, health checks and multi-instance isolation.

The gateway builds and runs as its own Python package `jiuwenswarm-gateway` with two entry points: `jiuwenswarm-gateway` (gateway + channels) and `jiuwenswarm-acp` (ACP bridge).

> This repository is being prepared for an independent pipeline. During the transition the package still depends on `workswarm` (the `jiuwenswarm.*` modules) and will shed that dependency once the import decoupling is complete.

### Why JiuwenSwarm Gateway

| Capability                     | Value                                                                                                                                                                                          |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Multi-channel access           | One process serves the Web UI, TUI, ACP clients and IM platforms (Xiaoyi, Feishu, DingTalk, WeCom, Personal WeChat, Telegram, Discord, Slack, WhatsApp) with per-channel lazy loading          |
| Request routing                | Every client request is normalized and forwarded to the AgentServer over one E2A WebSocket; responses and stream chunks are demultiplexed by request id                                         |
| Session & project routing      | Gateway keeps routing state (session, project, work mode, channel binding) so clients can reconnect or switch without losing the conversation                                                  |
| Scheduled tasks                | Cron store, scheduler and command acknowledgement live in the gateway; jobs are executed by the AgentServer; system-owned `proactive.tick` jobs cannot be created or edited manually          |
| Media & file forwarding        | Files from IM platforms are persisted through the AgentServer — the gateway never writes into the user's project directory                                                                     |
| Security                       | WebSocket origin checks, user-id whitelist, explicit stripping of client-forged auth keys, and credentials forwarded only from authenticated channels                                            |
| Protocol bridges               | ACP, A2A, SSH relay and web proxy channels share the same routing layer                                                                                                                        |
| Health & heartbeat             | Periodic health checks and heartbeat keep the gateway/AgentServer pair observable and let the supervisor restart a stuck half                                                                   |
| Multi-instance isolation       | `JIUWENSWARM_HOME` / `JIUWENSWARM_DATA_DIR` isolate workspaces, and a workspace lock prevents two gateways from serving the same instance                                                        |

## Architecture

```text
 Web UI / TUI / ACP / IM channels
              │  WebSocket (E2A frames)
              ▼
     JiuwenSwarm Gateway
       ├─ MessageHandler + ChannelManager
       ├─ WebChannel (uvicorn) / TUI route
       ├─ Cron scheduler · heartbeat · health check
       └─ routing / session binding
              │  AgentServer WebSocket (E2A)
              ▼
      jiuwenswarm-agentserver
```

The gateway is stateless with respect to agent execution: everything that touches the workspace, the model credentials or the tool sandbox is executed by the AgentServer.

## Requirements

- Python 3.11 ~ 3.13
- [uv](https://docs.astral.sh/uv/)
- Network access to `gitcode.com` (dependencies include git sources)

## Install

### From Source

```bash
git clone https://gitcode.com/openJiuwen/agent-gateway.git
cd agent-gateway
uv sync
uv run jiuwenswarm-gateway --help
```

All third-party dependencies are declared in `pyproject.toml`. `workswarm` is a transitional hard dependency — the gateway still imports `jiuwenswarm.*` modules; it will be removed once the decoupling is finished.

If `uv sync` is slow or fails on the git sources, configure an index mirror first:

```bash
export UV_DEFAULT_INDEX=https://pypi.org/simple
uv sync
```

### From Wheel

```bash
bash scripts/build.sh --wheel
pip install dist/jiuwenswarm_gateway-*.whl
```

## Quick Start

```bash
# Keep the workspace of this instance separate
export JIUWENSWARM_HOME="$PWD/.local-home"

# AgentServer (southbound) and WebChannel (northbound)
export AGENT_SERVER_HOST=127.0.0.1
export AGENT_SERVER_PORT=18092
export WEB_HOST=127.0.0.1
export WEB_PORT=19000

uv run jiuwenswarm-gateway --port 19000
```

Ready markers in the log:

- `[ExtensionManager] 加载 <name>` — an extension has been loaded
- `Uvicorn running on http://127.0.0.1:19000` — WebChannel is up
- `[Cron] loaded N job(s) from ...` / `background_cleanup: started ...` — cron and background cleanup are running

A `[App] Another Gateway is already serving this workspace` error means another gateway holds the workspace lock; stop it or use a different `JIUWENSWARM_HOME`.

### Command-Line Options

| Option                          | Description                                                                                   |
| ------------------------------- | --------------------------------------------------------------------------------------------- |
| `-u, --agent-server-url <URL>`  | AgentServer WebSocket URL; overrides `AGENT_SERVER_URL` / `AGENT_SERVER_HOST` + `PORT`        |
| `-H, --host <HOST>`             | WebChannel bind host (default `WEB_HOST` or `127.0.0.1`)                                       |
| `-p, --port <PORT>`             | WebChannel bind port (default `WEB_PORT` or `19000`)                                          |
| `--web-path <PATH>`             | WebChannel WebSocket path (default `WEB_PATH` or `/ws`)                                        |
| `--name <name>`                 | Start a named instance from `instances.yaml`                                                  |
| `--dotenv <path>`               | Load environment variables from a `.env` file at startup                                      |

### Environment Variables

| Variable                                          | Default                     | Description                                                    |
| ------------------------------------------------- | --------------------------- | -------------------------------------------------------------- |
| `JIUWENSWARM_HOME`                                | `~`                         | Workspace root; the instance directory is `.jiuwenswarm`       |
| `JIUWENSWARM_DATA_DIR`                            | unset                       | Data directory for multi-instance isolation                    |
| `AGENT_SERVER_URL`                                | derived                     | AgentServer WebSocket URL (highest priority)                   |
| `AGENT_SERVER_HOST` / `AGENT_SERVER_PORT`         | `127.0.0.1` / `18092`       | Used to build `ws://host:port` when the URL is unset           |
| `WEB_HOST` / `WEB_PORT` / `WEB_PATH`              | `127.0.0.1` / `19000` / `/ws` | WebChannel (uvicorn) listen address                          |
| `GATEWAY_HOST` / `GATEWAY_PORT`                   | `127.0.0.1` / `19001`       | TUI route listen address                                       |
| `AGENT_CONNECT_RETRY` / `AGENT_CONNECT_RETRY_INTERVAL` | `20` / `3`             | Southbound connection retries / interval in seconds            |

### config.yaml

The config file lives at `$JIUWENSWARM_HOME/.jiuwenswarm/config/config.yaml`. It is optional for a first run — the gateway warns and uses defaults when it is missing. To start with every IM channel disabled:

```yaml
channels: {}
health_check:
  every: 60
  target: web
```

Channels (`feishu`, `dingtalk`, `telegram`, `discord`, `slack`, `wecom`, `wechat`, `xiaoyi`, `whatsapp`) are loaded lazily: only the entries present under `channels` are initialized, together with their dependencies.

## Channels

Enable a channel in the Web UI, or in `config.yaml` with `enabled: true` and that platform's credentials.

| Region        | Channels                                                                                                                                                                                                                                                   |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| China         | Xiaoyi, Feishu (Lark), DingTalk, WeCom (WeChat Work), Personal WeChat                                                                                                                                                                                       |
| International | Telegram, Discord, Slack, WhatsApp                                                                                                                                                                                                                          |

Capabilities differ per platform: Xiaoyi and WhatsApp are private chat only; Feishu, WeCom, DingTalk, Telegram, Discord and Slack also work in groups, usually by @mentioning the bot. Feishu and WeCom additionally support the Digital Avatar feature. See [Channels](https://github.com/openJiuwen-ai/jiuwenswarm/blob/develop/docs/en/Channels.md).

## Local Validation

A self-contained walkthrough that mocks the AgentServer and drives the gateway through its `/tui` route is in [docs/local-validation.md](docs/local-validation.md). It covers install, workspace isolation, ports, startup markers, an upstream `chat.send` round trip and troubleshooting.

## Build

```bash
bash scripts/build.sh              # clean, then build wheel + sdist
bash scripts/build.sh --wheel      # wheel only
bash scripts/build.sh --sdist      # sdist only
bash scripts/build.sh --no-clean   # keep build/ artifacts
```

Artifacts are written to `dist/`:

- `dist/jiuwenswarm_gateway-<version>-py3-none-any.whl`
- `dist/jiuwenswarm_gateway-<version>.tar.gz`

## Test

```bash
./run_tests.sh              # all tests
./run_tests.sh -u           # unit tests only
./run_tests.sh -c           # tests + HTML coverage report
./run_tests.sh -p           # parallel (requires pytest-xdist)
```

`pytest.ini` enables coverage by default for `jiuwenswarm_gateway`:

- terminal report (`term-missing`)
- `htmlcov/index.html`
- `coverage.xml`

## Documentation

- Local validation: [docs/local-validation.md](docs/local-validation.md)
- E2A protocol (upstream): [E2A Protocol](https://github.com/openJiuwen-ai/jiuwenswarm/blob/develop/docs/en/E2A-protocol.md)
- JiuwenSwarm documentation: [Docs (EN)](https://github.com/openJiuwen-ai/jiuwenswarm/blob/develop/docs/README_EN.md)
- Open-source notice: [OPEN_SOURCE_SOFTWARE_NOTICE.md](OPEN_SOURCE_SOFTWARE_NOTICE.md)

## Contributing

We welcome developers to contribute to JiuwenSwarm Gateway:

- Report bugs, feature requests, or usage issues: [Issues](https://gitcode.com/openJiuwen/agent-gateway/issues)
- Submit code, documentation, or examples: [Pull Requests](https://gitcode.com/openJiuwen/agent-gateway/pulls)

Before contributing, read the [Contributing Guide](https://github.com/openJiuwen-ai/jiuwenswarm/blob/develop/docs/en/Contributing.md) for the debugging workflow, code style, and commit conventions.

## Community

| Channel          | Purpose                                                      | Link                                                          |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------- |
| Website          | Product info, updates, and ecosystem                         | [Visit Website](https://openjiuwen.com/en/)                   |
| SIG              | Technical roadmap, engineering practices, ecosystem building | [Join SIG](https://openjiuwen.com/en/community/sig-center)    |
| Swarm Skills Hub | Browse, publish, and reuse JiuwenSwarm Skills                | [Visit Swarm Skills Hub](https://swarmskills.openjiuwen.com/) |

## License

This project is licensed under [Apache License 2.0](LICENSE).

This product serves solely as a workflow orchestration tool and does not embed any AI model capabilities. When users integrate AI models for specific business scenarios, they shall bear full responsibility for compliance obligations under the EU AI Act and other relevant regulatory frameworks.
