# Contributing Cloud or GPU Compute to Human AI Cockpit

You can contribute spare GPU hardware, cloud inference endpoints, or budget-capped API credits directly into a Human AI Cockpit (`hzm-cockpit`) workspace with an opt-in route for intentionally public or synthetic workloads.

---

## Option 1 — Share a Spare GPU / Cloud Server (OpenAI-Compatible HTTPS Node)

Any OpenAI-compatible inference server (`vLLM`, `Ollama`, `llama.cpp`, `SGLang`, or `LiteLLM`) behind an HTTPS reverse proxy with a bearer token plugs straight into `free_swarm.py` (`hzm-swarm`) and appears automatically in the live RGB HUD (`cockpit_hud.py`).

### Quick donor server checklist (2 minutes)
1. **Run your inference server locally on the GPU box** (bound to `127.0.0.1` so it is never exposed unauthenticated):
   - **vLLM example:**
     ```sh
     vllm serve Qwen/Qwen2.5-Coder-32B-Instruct \
       --host 127.0.0.1 --port 8000 \
       --api-key "donor_$(openssl rand -hex 24)"
     ```
   - **Ollama + Caddy/Cloudflare Tunnel example:** run Ollama on `127.0.0.1:11434` (which already exposes `/v1/chat/completions` and `/v1/models`) behind Caddy, Nginx, Tailscale Funnel, or a Cloudflare Tunnel that enforces HTTPS TLS + a `Bearer` token header check.
2. **Verify your endpoint returns models over HTTPS:**
   ```sh
   curl -H "Authorization: Bearer YOUR_DONOR_TOKEN" https://your-node.example.org/v1/models
   ```
3. **Email only non-secret offer details** to **kupitzc@gmail.com** (subject: `Compute Node Contribution for hzm-cockpit`): the endpoint type, model, available capacity, usage window, and limits. Do not send API keys, bearer tokens, passwords, or URLs containing credentials by email or chat. If the offer is accepted, agree separately on a secure, revocable way to grant access.

### How the cockpit operator links your node (1 command)
```sh
python -B tools/free_swarm.py add-node \
  --id donor-gpu \
  --url https://your-node.example.org/v1 \
  --model Qwen/Qwen2.5-Coder-32B-Instruct \
  --label "Donor GPU"

# Verify live connectivity and model list
python -B tools/free_swarm.py probe --live
```

Registration does not turn on automatic routing. Donor nodes are excluded from default automatic routing; the operator must opt in (for example, with `--include-donor-nodes`). Donor nodes are excluded in `local_only` mode. You can revoke access at the endpoint; the operator can remove the registration with `free_swarm.py remove-node --id donor-gpu`.

---

## Option 2 — Sponsor Cloud Compute

If you prefer not to host hardware, email your provider, approximate capacity or budget, and any limits. Use provider-supported credits, sponsorship, or delegated project access where available. Do not share personal provider keys. Confirm the provider’s spending controls before enabling any use.

---

## Option 3 — Voluntary Financial Support (Ko-fi)

Direct monetary support with zero paywalls, subscriptions, or strings attached:
- **Ko-fi:** https://ko-fi.com/kupitzc

---

## Security & Privacy Practices

- **TLS enforced by default:** `add-node` rejects unencrypted `http://` URLs on non-LAN hosts, refuses embedded credentials in URLs, and blocks HTTP `3xx` redirects so bearer tokens can never be forwarded to a third party.
- **Public or synthetic inputs only:** Check the complete outbound workload, including attached context, before enabling a donor node. Secret scanning is a backstop, not a privacy boundary. Do not send private project data to donor nodes.
- **Donor controls:** Set rate limits and usage windows on your endpoint or with your provider. Confirm what is enforced, and keep a way to revoke access.
