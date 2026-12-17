# OpenViking SDK for Workshop

This SDK provides the OpenViking context database for AI agents inside a workshop: the self-hosted server with its HTTP API and MCP endpoint, the `ov` CLI, and the Agent Plugins package that connects coding agents to it. Configuration and data under `~/.openviking` — and the project's `.openviking/ov.conf`, when present — are persisted on the host to keep memories, resources and skills across workshop updates.

## Reference workshop

A minimal workshop:

```yaml
name: dev
base: ubuntu@24.04
sdks:
  - name: openviking-cli
    channel: latest/edge
  - name: system
    plugs:
      openviking-api:
        interface: tunnel
        endpoint: localhost:1933
      openviking-mcp:
        interface: tunnel
        endpoint: localhost:1934
    slots:
      openviking-embedding-key:
        interface: secret
        attributes:
          service: openviking
          account: embedding-api-key
      openviking-vlm-key:
        interface: secret
        attributes:
          service: openviking
          account: vlm-api-key
```

This demonstrates the two tunnel slots reaching the host and the `system` secret slots the model credentials are read from.

## Channels

Only channels with a published revision can be used in a workshop definition; the reference workshop above uses `latest/edge` for that reason. Check the current state with `sdk info openviking-cli`.

| Channel | Version | Build | Base | Rev | Size |
|---|---|---|---|---|---|
| `latest/stable` | - | - | - | - | - |
| `latest/candidate` | - | - | - | - | - |
| `latest/beta` | - | - | - | - | - |
| `latest/edge` | 0.2.0 | 2026-12-16 | ubuntu@24.04 | 2 | 281.42MB |

## Using the SDK

### Prerequisites, project layout

1. Workshop 0.9.8 or later on an LXD container workshop. The SDK is built for `ubuntu@24.04` on `amd64` and `arm64`.
2. Two model credentials in the host keyring for the default configuration: one for the embedding model, one for the vision-language model (see [Connect the model credentials](#connect-the-model-credentials)).
3. On launch and refresh, `setup-base` installs Node.js (the Agent Plugins MCP proxy needs it), writes `/etc/profile.d/openviking.sh`, puts `openviking-server` and `ov` on `PATH` and installs the `openviking` service; `setup-project` seeds the model configuration in `/project/.openviking/ov.conf` and `~/.openviking/ov.conf`, the CLI files in `~/.openviking/`, and starts the service.

### Connect the model credentials

With the seeded configuration, which references `${OPENVIKING_EMBEDDING_API_KEY}` and `${OPENVIKING_VLM_API_KEY}`, the server does not start until both secret plugs are connected: until then the `openviking` service restarts every 30 seconds and the tunnel ports are closed. A configuration that carries its own keys, or a keyless provider, starts without them. The SDK reports healthy as soon as its installation is verified, so the workshop reaches `ready` and you can connect the plugs and restart the service.

```bash
secret-tool store --label="OpenViking embedding key" --collection=default service openviking account embedding-api-key
secret-tool store --label="OpenViking VLM key" --collection=default service openviking account vlm-api-key

workshop connect dev/openviking-cli:embedding-api-key dev/system:openviking-embedding-key
workshop connect dev/openviking-cli:vlm-api-key dev/system:openviking-vlm-key
workshop exec dev -- sudo systemctl restart openviking
workshop exec dev -- curl -fsS http://127.0.0.1:1933/ready
```

The seeded `ov.conf` reads both keys from the environment the service exports and defaults to OpenAI models; see [Model configuration](#model-configuration). If the service does not come up, `workshop exec dev -- sudo journalctl -u openviking -n 50` shows why.

### Model configuration

`setup-project` seeds the model configuration from the OpenAI template on first launch, in two places: `/project/.openviking/ov.conf` (your project's copy) and `~/.openviking/ov.conf` (persisted in the `config` mount). The service and `OPENVIKING_CONFIG_FILE` use the project file when it exists and fall back to the home file otherwise (also when the project directory is not writable). Both read the keys from the environment the service exports, so `${OPENVIKING_EMBEDDING_API_KEY}` and `${OPENVIKING_VLM_API_KEY}` stay off disk; edit `provider`, `model`, `api_base` and `dimension` there for another provider. Only the `${...}` references present in the config are required, so dropping them — with a keyless provider or a literal key — starts the server without the secret plugs. Commit the project file to share a provider with the team, or add `.openviking/` to the project's `.gitignore`.

### Use it from another SDK or agent

Inside the workshop the API is at `http://127.0.0.1:1933` and the MCP endpoint at `http://127.0.0.1:1933/mcp`. A login shell also exports `OPENVIKING_URL`, `OPENVIKING_MCP_URL`, `OPENVIKING_CONFIG_FILE`, `OPENVIKING_CLI_CONFIG_FILE` and `OPENVIKING_AGENT_PLUGINS`, so other SDKs and agents need no wiring:

```bash
workshop exec dev -- bash -lc 'ov ls viking://'
workshop exec dev -- bash -lc 'curl -fsS -X POST "$OPENVIKING_MCP_URL" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-06-18\",\"capabilities\":{},\"clientInfo\":{\"name\":\"demo\",\"version\":\"1\"}}}"'
```

Agents that load Agent Plugins 1.0 packages point at `$OPENVIKING_AGENT_PLUGINS`: the package registers the `openviking` MCP server over stdio and ships the memory skills.

From the host, the tunnel slots make the same endpoints reachable at `http://localhost:1933` and `http://localhost:1934/mcp` once the `system` plugs above are declared. Reaching the server from other machines needs `server.root_api_key` in `ov.conf` and a manual `workshop connect`, because a non-loopback plug is never connected automatically.

### Web Studio and TUI

The `openviking-api` tunnel puts the Web Studio on the host at `http://localhost:1933/studio/`; point it at `http://localhost:1933` and it connects to the workshop server:

![OpenViking Studio connected to http://localhost:1933](docs/studio-connect.png)

Inside the workshop, `ov tui` opens the terminal explorer against the same server:

![ov tui in the workshop shell](docs/ov-tui.png)

## Plugs (resources this SDK consumes)

### `config`

* Interface: `mount`
* Workshop target: `/home/workshop/.openviking`
* Purpose: keeps `ov.conf`, `ovcli.conf`, the context data and the logs across workshop updates.

### `models`

* Interface: `mount`
* Workshop target: `/home/workshop/.cache/openviking`
* Purpose: keeps downloaded models, such as the local embedding model, across workshop updates.

### `embedding-api-key`

* Interface: `secret`
* Purpose: the API key of the embedding model. The service reads it with systemd `LoadCredential=`, so the key never enters the SDK or a file it writes. Connect it by hand as shown above.

### `vlm-api-key`

* Interface: `secret`
* Purpose: the API key of the vision-language model, delivered the same way.

## Slots (resources this SDK provides)

### `openviking-api`

* Interface: `tunnel`
* Endpoint: `127.0.0.1:1933`
* Purpose: the HTTP API and Web Studio of the server. Add a plug of the same name to the `system` SDK to reach it from the host.

### `openviking-mcp`

* Interface: `tunnel`
* Endpoint: `127.0.0.1:1933`
* Purpose: the MCP endpoint served at `/mcp` on the same port, so host MCP clients can use a port of their own.

## Documentation and guidance

* [OpenViking documentation](https://docs.openviking.ai/)
* [Server deployment](https://docs.openviking.ai/en/guides/03-deployment)
* [MCP tools and protocol](https://docs.openviking.ai/en/guides/06-mcp-integration)
* [Workshop SDK documentation](https://ubuntu.com/workshop/docs/)

## Community and support

* [OpenViking on GitHub](https://github.com/volcengine/OpenViking)
* Please review our [Code of Conduct](https://ubuntu.com/community/ethos/code-of-conduct) before participating.

## Contributions

All contributions, including code, documentation updates, and issue reports, are welcome!

* Open issues or pull requests on this repository.

## License and copyright

Copyright 2026 maurorcn.

The SDK definition, hooks, wrappers and tests in this repository are licensed under GPL-3.0-only; see [LICENSE](LICENSE). The agent skills under `.agents/skills/` are GPL-3.0-only, © Canonical Ltd. The SDK installs OpenViking, which is licensed AGPL-3.0, © Volcano Engine and the OpenViking contributors; the Agent Plugins package is Apache-2.0. See [LICENSING.md](https://github.com/volcengine/OpenViking/blob/main/LICENSING.md) upstream.
