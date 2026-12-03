# LiteLLM AI gateway: Docker Compose learning guide

This folder runs the [LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/docker_quick_start) with PostgreSQL. LiteLLM gives your apps one OpenAI-compatible API. PostgreSQL holds models added in the Admin UI, virtual keys, and spend records. The Compose file exposes only LiteLLM on `127.0.0.1:4000`; PostgreSQL stays on Docker's private network.

## Architecture

```mermaid
flowchart LR
    A[Your application<br/>OpenAI-compatible client] -->|HTTP + virtual key| G[LiteLLM Proxy<br/>localhost:4000]
    U[You in a browser<br/>Admin UI] -->|Configure models and keys| G
    G <-->|Models, virtual keys,<br/>spend records| D[(PostgreSQL<br/>Docker volume)]
    G -->|Provider API key| P[AI provider<br/>for example OpenAI]
```

The provider is not part of this Compose stack. You choose and connect a provider after the gateway starts. Your application uses a LiteLLM virtual key; it does not need the provider's raw API key.

## Request flow

```mermaid
sequenceDiagram
    participant App as Your application
    participant GW as LiteLLM gateway
    participant DB as PostgreSQL
    participant AI as AI provider
    App->>GW: POST /v1/chat/completions + virtual key
    GW->>DB: Validate key and find model settings
    DB-->>GW: Key permissions and model route
    GW->>AI: Send model request with provider credential
    AI-->>GW: Model response and usage
    GW->>DB: Record request spend/usage
    GW-->>App: OpenAI-compatible response
```

## Files

| File | Purpose |
| --- | --- |
| `compose.yaml` | Defines LiteLLM, PostgreSQL, health checks, localhost port, and persistent database storage. |
| `.env` | Your local secrets; created for this setup and ignored by Git. |
| `.env.example` | Safe template for recreating `.env`. |
| `.gitignore` | Keeps `.env` out of Git. |

## 1. Start the gateway

Open PowerShell in this folder:

```powershell
Set-Location C:\Seema\Pracitce\litellm-gateway
docker compose config --quiet
docker compose up -d
docker compose ps
```

If you need to make a new `.env`, copy `.env.example` and replace all three example values with different, long random values before starting. The master key should begin with `sk-`. Do not regenerate the salt key after you store provider credentials: LiteLLM uses it to encrypt those credentials.

Open <http://localhost:4000/ui>. Sign in as `admin` with the `LITELLM_MASTER_KEY` from `.env` as the password. The first image pull can take a few minutes.

## 2. Add an AI provider and model

In the Admin UI, open **Models + Endpoints → Add Model**. Choose your provider and model, enter that provider's API key, then use **Test Connect** and **Add Model**. You can use the Playground for a first prompt. A real provider credential is required for model requests and may incur provider charges.

The gateway has no model configured initially. This lets the stack start without putting a provider key in a file. Models you add in the UI are stored in PostgreSQL, so they survive container restarts.

## 3. Create an application key

In **Virtual Keys**, choose **Create New Key**, give it a name, and copy the result immediately. Use this virtual key in your applications. Keep the master key for administration.

For example, replace `YOUR_MODEL_NAME` with the model name shown in the Admin UI. In PowerShell:

```powershell
$virtualKey = Read-Host 'Paste LiteLLM virtual key'
$body = @{
    model = 'YOUR_MODEL_NAME'
    messages = @(@{ role = 'user'; content = 'Say hello in one sentence.' })
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Uri 'http://localhost:4000/v1/chat/completions' `
    -Method Post `
    -Headers @{ Authorization = "Bearer $virtualKey" } `
    -ContentType 'application/json' `
    -Body $body
```

An OpenAI-compatible SDK can use `http://localhost:4000` as its base URL and your virtual key as its API key.

## Check health and troubleshoot

```powershell
docker compose ps
docker compose logs --tail=100 litellm
docker compose logs --tail=100 db
Invoke-RestMethod http://localhost:4000/health/readiness
```

The readiness endpoint checks whether the gateway can reach its database; it does not call an AI model. A green gateway health check therefore does not prove a provider API key works. Test the model in the Admin UI or Playground. If port 4000 is occupied, change the host-side `4000` in `compose.yaml` and use that port in the URLs above.

## Stop, restart, and keep data

```powershell
docker compose down        # stop; keep the PostgreSQL volume
docker compose up -d       # restart with saved models and keys
```

`docker compose down --volumes` deletes the PostgreSQL data, including saved models, virtual keys, and spend records. Keep a backup of `.env` and the database volume if you need to restore this setup. Pin the LiteLLM image to a tested release tag or digest before using this beyond local learning.

## Source documentation

- [LiteLLM Docker quickstart](https://docs.litellm.ai/docs/proxy/docker_quick_start)
- [LiteLLM health checks](https://docs.litellm.ai/docs/proxy/health)
- [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys)
