# Bring AI Local — Build your private LLM server

### (zero cloud, zero privacy concerns, your data stays in your house)

[![View on SmartHomeTricks](https://img.shields.io/badge/View_on-SmartHomeTricks-blue?style=for-the-badge&logo=homeassistant&logoColor=white)](https://smarthometricks.sirri.it/use_cases/private-llm-server/)

Turn a Mac Studio always-on into a private AI inference server with oMLX — serving OpenAI-compatible models over your local network, for Home Assistant agents, automation workflows, coding tools like opencode and similar, and other AI tools. Without sending your data to the cloud anymore.

<sub>***Date*:** *27/12/2026*<br/>***Tag:*** *Apple Silicon, oMLX, Local AI, Home Assistant, n8n, Opencode, LLM, Inference Server*</sub>

---

![preview](./private-llm-server.webp)

Since I wrote the [Build a personal AI for your home — with a private knowledge base](../personal-ai-private-knowledge-base) article — where I connected a local knowledge base to cloud LLMs — I've dreamed of running a local LLM server and pointing my home's AI agents at it. The idea of a **truly private AI** — one that never sends data to the cloud, never charges subscription fees, and runs on hardware I control — is compelling, but capable hardware is scarce, and prices for it are sky-high. 

But now, finally, I did it!




## The Hardware

I hunted for a used Mac Studio M1 or M2 Ultra with 64 GB of unified memory for almost a year. They weren't available in my area, most sellers refused to ship, and I got scammed on a well-known marketplace: fortunately I didn't lose any money, but I did lose weeks of patience and enthusiasm. Eventually, I had to settle for a compromise — a **Mac Studio M1 Max, 32 GB, 24-core GPU** — at a fair price. Certainly it's a compromise forced by hardware limits, but for now it's enough to cover all my use cases, automations, and autonomous processes — which are now completely local. When I need more powerful models for reasoning or coding, I can always fall back to a frontier model through Opencode.


### Why I opted for a Mac Studio?

Among the options for running AI locally, the Mac Studio is **architecturally the best fit**. Apple's **unified memory architecture** means the GPU and CPU share the same memory pool: there's no data copy between system RAM and VRAM, which is the bottleneck on traditional PCs with discrete GPUs. The **memory bandwidth** of the Ultra model (up to 800 GB/s) is almost as high as the 1,000 GB/s of high-end NVIDIA cards. And the **low power consumption** means the machine can run 24/7 without turning your electricity bill into a horror story.

It's also **silent, compact, and runs cooler** than a traditional PC — ideal for installing in a rack or technical cabinet without thermal or noise concerns. I initially considered a mini PC with an external GPU via OCuLink, but the **OCuLink bottleneck** — the external PCIe link adds latency and limits bandwidth compared to a GPU connected directly to the motherboard — and the **price comparable to a used Mac Studio** made it a non-starter.

### A quick reality check on 32 GB

Unified memory on Apple Silicon is shared between CPU, GPU, and Neural Engine. macOS reserves about 4–6 GB, leaving **23–27.9 GB** for AI models — a ceiling that actually oscillates throughout the day depending on what else runs on the machine (nothing in my case, It's dedicated to local LLM inference).

**One large model at a time.** Two models around 17–19 GB simply can't coexist. A large model plus a small one (≤ 4 GB) is possible when the ceiling is high enough.

This is why the choice of model matters enormously — not just size, but *architecture*. What I'm using right now while writing this article is the **Qwen4-35B-A3B-oQ3e-mtp** — a 35B-parameter MoE (Mixture-of-Experts) model with 3 billion active parameters, quantized to 4-bit (a compression technique that reduces model size and RAM usage by storing weights in 4-bit precision instead of 16-bit, with minimal quality loss). It occupies 30 GB on disk (17 GB resident in RAM thanks to Engram offload to SSD), runs at **72.7–73.1 tokens/second**, and uses only **20 KB of KV cache per token** (the model's working memory for each conversation turn — smaller cache means less RAM needed for long chats). (This will likely change as models evolve, but today, this is the sweet spot.)

A MoE model is **2–3.5× faster** than a dense model of comparable quality because only a subset of parameters activates per token. The same workload on a 30B dense model would run at 13 tps or less. On 32 GB, architecture beats raw parameter count every time.

There's nothing beyond 32 GB that I can afford — and 64, or more, would be ideal for the heaviest workloads.

Another compromise I had to make was bandwidth: the M1 Max has **400 GB/s** of unified memory bandwidth, which leads to acceptable performance and speed but obviously not comparable with the double **800 GB/s** of the Ultra model or the **1,000 GB/s** of a good NVIDIA card.

**My recommendation**: if budget allows, go **M3 Ultra** (or newer) **with at least 128 GB**. It's the sweet spot — enough memory for 70B models, excellent bandwidth, and future-proof for when models get larger. 64 GB is the minimum I'd suggest for serious work; 32 GB (like mine) is fine for MoE models but you'll hit limits quickly.




## The software

There are several ways to expose a local LLM server: **[Ollama](https://ollama.com)** is the
most popular and most user-friendly, with a huge model library and a simple CLI. There's also
[vLLM](https://docs.vllm.ai), [Text Generation Inference](https://huggingface.co/docs/text-generation-inference), and
several others. Each has trade-offs in speed, memory efficiency, and model support.

I chose **[oMLX](https://github.com/orcode-ai/omlx)** because it's built **specifically for
Apple Silicon** and leverages the Unified Memory Architecture (UMA) in ways that general-purpose
servers can't. oMLX loads models directly into unified memory, uses the GPU (or Neural Engine)
for inference, and exposes a standard OpenAI-compatible REST API — so any tool that talks to
ChatGPT or Claude can talk to *your* Mac. It's lightweight, fast, and designed for the hardware
I chose.

This article walks you through setting up oMLX on an Apple Silicon Mac, managing models, and
pointing your home's AI agents at it.



## How It Works

oMLX exposes a standard **OpenAI-compatible REST API**, so any tool that speaks the OpenAI format — from n8n workflow nodes to Home Assistant integrations to development tools like OpenCode — can point at your Mac's local IP on port `8000`. The client sends a standard chat-completion POST, oMLX loads the requested model into Apple's unified memory, runs inference directly on the GPU, and streams the response back over HTTP. The key-value cache, stored on your SSD, avoids re-computing the same prompt prefixes across conversations.

For large models that exceed available RAM, oMLX uses **Engram offload**: the model weights
are split between RAM and SSD. The key distinction is between **hot** and **cold** layers. Hot
layers are the model components used on almost every token, so they stay resident in unified
memory. Cold layers are the MoE experts used only for specific kinds of content, so they live
on SSD and are loaded into memory only when requested.

That is why a 30 GB model can run comfortably on a 32 GB Mac: the SSD is not replacing RAM, it
is acting as selective expansion storage for the parts of the model that are not needed
continuously.

No cloud provider. No API quotas. No data leaves your network.

![oMLX architecture overview — client talks to the local server which loads models into GPU memory](./architecture-overview.webp "oMLX data flow")



## Step 1: Prepare the Mac Studio as an always-on server

Before installing oMLX, the Mac Studio needs to behave like a server: always on, always connected, waking when needed, sleeping the display but not the system. Here's how to get there.

### 1.0 Disable FileVault and enable automatic login

For a server that must come back online unattended after a power outage or reboot, macOS's FileVault encryption is a blocker: with FileVault on, the Mac halts at the pre-boot unlock screen and waits for a password — no services start until someone types it. Automatic login requires FileVault to be off.

**Via System Settings:**

1. Open **System Settings → Privacy & Security → FileVault**.
2. Click **Turn Off** and confirm. Decryption takes a few minutes to over an hour depending on disk size — the Mac stays usable during this process.
3. Once decryption finishes, go to **System Settings → Users & Groups**.
4. Set **Automatically log in as** to your user account and enter the password.

**Via Terminal** (for scripted setup):

```bash
# Check current FileVault status
fdesetup status

# Disable FileVault (triggers decryption)
sudo fdesetup disable

# Enable automatic login (replace 'youruser' with your short username)
sudo defaults write /Library/Preferences/com.apple.loginwindow autoLoginUser youruser
```

> [!WARNING]
> **Security trade-off:** with FileVault off and auto-login on, anyone with physical access to the machine can read all data and access your accounts. For a home server behind your firewall this is usually acceptable, but consider a dedicated standard user account with limited privileges rather than your primary admin account.

### 1.1 Disable system sleep

macOS will put the machine to sleep after a period of inactivity — unacceptable for a server. You can disable sleep via **System Settings** or via the terminal.

**Via System Settings:**

1. Open **System Settings → Lock Screen** (on macOS Sequoia).
2. Set both **Turn display off on** and **Put the computer to sleep when the display is off** to **Never**.

Alternatively, on older versions or for desktop Macs:

1. Open **System Settings → Battery → Options**.
2. Set **Put hard disks to sleep when possible** to **Never**.
3. Make sure **Wake for network access** is checked — this lets the Mac Studio boot into its listening state on demand after a power cycle.

**Via Terminal** (guarantees a complete lock-down):

```bash
# Keep the display off but don't sleep the system
pmset -a displaysleep 0
pmset -a disablesleep 1

# Disable sleep on power loss (restart behavior is fine)
pmset -a restartonsleep 0
```

Check your settings apply:

```bash
pmset -g custom
```

Verify that `displaysleep`, `sleep`, and `disksleep` are all set to `0` (or `never`).

### 1.2 Enable wake on LAN (optional but useful)

If you want the ability to wake the Mac Studio from powered off (or deep sleep) via the network, enable Wake on LAN through **System Settings** or the terminal.

**Via System Settings:**

1. Open **System Settings → Network**.
2. Select your active interface (Wi-Fi or Ethernet).
3. Click **Details…** (or **Advanced…** on older macOS).
4. Go to the **Wake** tab and check **Wake for network access**.

**Via Terminal:**

```bash
networksetup -setwakeonwlan on
```

> [!NOTE]
> **Wake on LAN:** works over Wi-Fi (`networksetup -setwakeonwlan on`) and Ethernet (`networksetup -setwakeonwired on`). If your Mac Studio is wired, prefer the Ethernet variant for reliability.

### 1.3 Install, configure and start oMLX

Download oMLX from the [official site](https://omlx.ai/) and follow the installation instructions for macOS. At a certain point, an API key will be generated — save it securely, as you'll need it for client configuration (Home Assistant, n8n, Hermes or any other client).

**Start the server.** By default, oMLX binds only to `localhost` — meaning only the Mac itself
can talk to it. To let other devices on your network reach the server (Home Assistant, n8n,
your phone), bind to all interfaces: `0.0.0.0:8000`

> [!IMPORTANT]
> **Network exposure: local network + VPN only.** My Mac Studio is reachable **only** on the
> local network and through my Tailscale VPN — it is **not** publicly exposed on the
> internet. In this scenario, a reverse proxy is unnecessary. If you *do* need to expose oMLX
> publicly, you should:
>
> 1. **Always use a reverse proxy** (Caddy, Nginx, Traefik) with TLS termination — never
>    expose oMLX without encryption.
> 2. **Enforce API key authentication** on every endpoint.
> 3. **Restrict access with IP allow-listing** (e.g. Cloudflare Access, Zero Trust) so only
>    authorised IPs or users can reach the API.
> 4. **Add rate limiting** to prevent abuse and token exhaustion.
> 5. **Never use oMLX's default configuration** in production — audit the config file for
>    any `allow-anonymous` or similar flags.
>
> For a homelab setup like mine, binding to the local network + VPN is the recommended and
> simplest approach.

Now the server listens on **`0.0.0.0:8000`** and can be reached from any device
on your local network at the Mac's IP address (`http://[your-mac-studio-ip]:8000`).

**Verify and open the dashboard.** Check that the server is running:

```bash
curl http://[your-mac-studio-ip]:8000/api/v1/health
```

But the best way to verify everything is working is to open the oMLX web dashboard at:

```
http://[your-mac-studio-ip]:8000/dashboard
```

This interactive dashboard shows GPU utilisation, memory usage, loaded models, queue length,
and lets you manage models, create API keys, and monitor requests in real time.

![Screenshot of the oMLX web dashboard showing GPU and memory usage](./omlx-dashboard.webp "oMLX dashboard — GPU, memory and request stats")

### 1.4 Run as a background service

For a Mac Studio that's always on, set up oMLX as a `launchd` service so it starts at boot:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.omlx.server</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/omlx</string>
        <string>serve</string>
        <string>--bind</string>
        <string>0.0.0.0:8000</string>
    </array>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/[your-user]/.omlx/omlx.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/[your-user]/.omlx/omlx-error.log</string>
</dict>
</plist>
```

Save this as `~/Library/LaunchAgents/com.omlx.server.plist`, then:

```bash
launchctl load ~/Library/LaunchAgents/com.omlx.server.plist
```

### 1.5 Monitor memory and performance

Periodically check what oMLX is doing:

```bash
curl http://[your-mac-studio-ip]:8000/admin/api/activity
```

Keep an eye on:
- **GPU utilization** — should spike during inference, idle between requests.
- **Memory usage** — stay under ~28 GB for stable operation on a 32 GB Mac.
- **Response time** — MoE models typically respond in 1–3 seconds for standard prompts.

> [!TIP]
> **Pro tip:** If response times creep above 5 seconds, check whether macOS is swapping.
> Close unused apps, or reduce your context window length. Swapping to RAM kills latency;
> swapping to SSD is tolerable but still slower.




## Step 2: Choose and manage your models

### 2.1 Downloading models

Models are downloaded directly from Hugging Face or compatible repositories. To pull a model
into your shared model directory:

```bash
omlx model pull --repo <model-identifier> --dest /Users/Shared/.omlx/models
```

Check what's already downloaded:

```bash
omlx model list
```

But you can also download models directly from oMLX's dashboard. The dashboard shows a curated list of compatible models, their sizes, and quantization options. Click **Download** next to the model you want, and it will be pulled into your shared model directory. You can also manage versions, delete old models, and see which models are currently loaded in memory.

### 2.2 Understanding Apple Silicon constraints

With 32 GB of unified memory, here's the practical ceiling: oMLX can dynamically use **23–27.9 GB**
for model weights and inference (the rest is reserved for macOS). That means:

- **One large model at a time** — you can't run two 13B+ models simultaneously.
- **Context window matters** — longer prompts consume more active memory.
- **Quantized models** give you more room. A 7B model quantized to 4-bit fits easily; the same
  model unquantized may not.

| Model class | Approx. RAM needed | What it's good for |
|-------------|-------------------|-------------------|
| 3B–7B (quantized) | 2–5 GB | Chat, summary, classification |
| 7B–13B (quantized) | 5–8 GB | Reasoning, code, RAG pipelines |
| 13B–30B (quantized) | 8–16 GB | Complex reasoning, multi-step tasks |
| 30B+ (quantized) | 16–28 GB | The absolute edge of what 32 GB supports |

> [!NOTE]
> **Rule of thumb:** the larger the model, the more it competes with macOS for memory. If
> your Mac starts swapping, reduce context length or switch to a smaller model.

### 2.3 MoE vs. dense models

oMLX supports both **Mixture-of-Experts (MoE)** and **dense** architectures. The key
difference for local inference:

- **MoE models** activate only a subset of parameters per token, making them **2–3.5× faster**
  than dense models of equivalent quality — at the cost of slightly higher memory use for
  the full parameter set.
- **Dense models** use all parameters for every token. Slower, but sometimes more precise for
  niche tasks.

For home automation use cases (summarizing sensor data, responding to voice commands,
generating notifications), MoE models give you the best speed-to-quality ratio. My go-to is
a MoE model quantized to 4-bit, which responds in under 2 seconds for typical prompts.

### 2.4 Beyond chat: embedding, OCR, and other model types

oMLX serves more than chat models. Through the same OpenAI-compatible API, it can run
**embedding models** (`POST /v1/embeddings`), **OCR models**, and other specialized
architectures — all loaded into unified memory alongside (or instead of) your chat model.
This matters for RAG pipelines and document processing: instead of sending your documents to
cloud APIs for embedding or OCR, you can run everything locally and keep your data inside
your house.

In my case, the chat model (Qwen4) is the primary resident, but I need a **second model always
loaded**: the embedding model. It's small enough to coexist (0.56 GiB vs 17.05 GB for Qwen4),
and it's used by the RAG workflow for both document ingest and query embedding. I also have
**DeepSeek-OCR-8bit** (3.66 GB) installed for document extraction — tables, forms, and
structured data from PDFs — though it's loaded on demand rather than kept resident.

I installed **`mlx-community/bge-m3-mlx-8bit`** — a 0.56 GiB model that produces
**1024-dimensional normalized vectors**, compatible with Qdrant's Cosine distance. The key
constraint: it must coexist with the chat model in unified memory. My Qwen4 occupies 17.05 GB
resident (with Engram offload to SSD), and the embedding adds ~0.6 GB — together they fit
comfortably within the 23–27.9 GB ceiling on a 32 GB Mac.

**Quantization matters.** For embedding models, prefer **8-bit or fp16** over 4-bit: the
dimensional fidelity of the vectors drops noticeably at 4-bit, and since the embedding model
is small, the RAM savings don't justify the quality loss.

**Batch size.** oMLX's `scheduler.embedding_batch_size` (default 32) controls how many
documents are embedded per batch. For ingest pipelines with hundreds of chunks, this keeps
memory pressure predictable.

**Reranker not installed.** A reranker (e.g. `bge-reranker-v2-m3`, ~0.31 GiB) would improve
retrieval precision but requires an extra node in the workflow. I left it as a future option —
the current setup works well without it.

### 2.5 Fine-tuning for Apple Silicon

With 32 GB of unified memory, oMLX's defaults aren't always optimal. Here are the settings I've found worth adjusting:

**GPU wired limit.** macOS caps GPU-wired memory to ~75% of RAM (24 GB on 32 GB). Raise it to give oMLX more headroom:

```bash
sudo sysctl iogpu.wired_limit_mb=29696  # 29 GB
```

To persist across reboots, create a LaunchDaemon at `/Library/LaunchDaemons/it.sirri.omlx-wired-limit.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>it.sirri.omlx-wired-limit</string>
	<key>ProgramArguments</key>
	<array>
		<string>/bin/sh</string>
		<string>-c</string>
		<string>for i in $(seq 1 30); do /usr/sbin/sysctl iogpu.wired_limit_mb=29696 &gt;/dev/null 2&gt;&amp;1 &amp;&amp; exit 0; sleep 2; done; exit 1</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StandardOutPath</key>
	<string>/var/log/omlx-wired-limit.log</string>
	<key>StandardErrorPath</key>
	<string>/var/log/omlx-wired-limit.log</string>
</dict>
</plist>
```

Install it:

```bash
sudo install -o root -g wheel -m 644 it.sirri.omlx-wired-limit.plist /Library/LaunchDaemons/
sudo launchctl bootstrap system /Library/LaunchDaemons/it.sirri.omlx-wired-limit.plist
```

**Memory guard tier.** Set `memory.memory_guard_tier` to `aggressive` — it raises the soft/hard watermarks by ~1.4 GiB compared to `balanced`, letting oMLX push harder before throttling.

**Concurrent requests.** Default is `1` (serialized). Raise to `3` for parallel requests — the aggregate throughput stays similar, but latency is no longer additive: a short request can slip into a free slot instead of waiting behind a long generation.

**Chunked prefill.** Enable `scheduler.chunked_prefill: true` to split the prefill peak into chunks, reducing memory pressure spikes.

**Max context window.** Set per model: `131072` for Qwen4 (measured to work up to 138k tokens), `65536` for models used by Hermes. The value clients read from `/v1/models` → `max_model_len`.

**Profiles.** oMLX supports named profiles — settings bundles applied on top of a model without extra RAM. I use three profiles (`voice`, `router`, `writer`) for different use cases. More on profiles in Step 3, when we point your agents at the server.

> [!NOTE]
> **A note on tuning for your hardware.** The values in this article — wired limit, memory guard tier, concurrent requests, chunked prefill, context windows — are tuned for **my specific hardware**: a Mac Studio M1 Max with 32 GB of unified memory. If you're running on different hardware (M3 Ultra, M2 Max, a PC with discrete GPU, or a cloud instance), these settings will likely need adjustment. The memory ceiling, bandwidth, and SSD speed all change the optimal configuration.
>
> Rather than copying my numbers blindly, I suggest letting an AI agent handle the tuning for you. Use a **cloud model as a third-party orchestrator** (not your local model) to analyze your hardware, read oMLX logs, and adjust settings iteratively. The reason: when the agent runs on the same local model, unloading or testing can bias the session — the model you're tuning is also the one doing the tuning, creating a circular dependency. A cloud orchestrator stays external, observes objectively, and can iterate without interfering with the local inference you're trying to optimize.




## Step 3: Point your home's AI agents at it

Even if oMLX exposes also a web chat interface, I don't use it directly but let my home's AI agents talk to it.
This new local LLM server can infact serve multiple clients simultaneously. Here's how I've integrated it across my home:

- **Home Assistant** — voice assistant (Assist pipeline) for natural language commands
- **n8n** — workflow automation, replacing all OpenAI API calls in existing workflows
- **OpenCode** — development tool on my Mac Mini for coding assistance
- **Hermes** — local chatbot/agent that uses oMLX as its LLM provider (currently just experimental in my setup)

Each client has different requirements: voice needs low latency, n8n needs deterministic routing, development tools need writing quality. This is where **oMLX profiles** come in — named settings bundles that adapt the same model to different use cases without loading multiple models.

### 3.1 oMLX profiles

A profile is **not a model** — it's a named bundle of sampling settings applied on top of the already-loaded model at request time. Same weights, same KV cache, same engine; only the behaviour changes. Profiles add **zero extra RAM** — they only change how the model behaves, not what's loaded. For an inference server with limited memory like mine, this is more than a convenience — it's the whole point.

| Profile | Temperature | Thinking | Purpose |
|---|---|---|---|
| *(default — no suffix)* | 1.0 | on | Base model, general purpose |
| `voice` | 0.3 | off | Voice assistant (Home Assistant, Hermes) |
| `router` | 0.0 | off | n8n orchestrator, deterministic routing |
| `writer` | 0.65 | off | Prose writing (OpenCode default) |
| `rag` | 0.2 | off | RAG answers grounded on retrieved documents + tool use (Vector Store + Calculator) |

Each profile is exposed as `<model>:<name>` (e.g. `Qwen4-35B-A3B-oQ3e-mtp:router`). Clients pick the profile in the request; the model stays the same, only the sampling changes.

With more memory available, you could instead load several specialized models — one per use case — and that's a perfectly valid approach. But when memory is limited and only one model fits (or barely more), profiles give you the same flexibility without the reload cost.

**Why these five.**

- **Default (no suffix)** — temperature 1.0, thinking on. The general-purpose setting: creative, exploratory, and slow when you just need a classification.
- **`voice`** — the Assist pipeline can't afford silent reasoning. Measured on the same prompt (`What's 17 × 23?`): the base model takes 3.6 s and emits 300 tokens of reasoning, while `:voice` answers in **0.3 s with 3 tokens** and no reasoning at all. Temperature drops to 0.3 with a small repetition penalty (1.05) so spoken answers stay tight and don't loop.
- **`router`** — the opposite case: the n8n orchestrator is a **classification task**, not generation — it must pick one tool, deterministically. Temperature 0.0, thinking off, `top_k: 0` (MLX convention to disable top-k), repetition penalty 1.0. Verified: the same prompt twice returns the identical classification (3 tokens, no reasoning), and tool calling works with `tool_choice: auto`.
- **`writer`** — the prose default for OpenCode: natural sampling (0.65), but no reasoning, because on writing tasks thinking actively hurts.
- **`rag`** — the RAG workflow uses this for generating answers grounded on retrieved documents. The `:rag` profile (temperature 0.2, thinking off, `top_p: 0.9`, `top_k: 20`, `repetition_penalty: 1.05`) balances fidelity to retrieved chunks with natural language, and works with two tools: Vector Store for retrieval and Calculator for arithmetic.

**What thinking costs.** On writing and verification tasks, thinking costs 2–8× the time and 3–10× the tokens — and in the tests it made constraint adherence *worse* (extra word, added heading): reasoning consumes the attention needed to count and obey. That's why every profile except the base turns thinking off.

**Thinking budget.** On the base model I still enable `thinking_budget_enabled: true` with `thinking_budget_tokens: 400` — it caps reasoning instead of leaving it unlimited: three times faster, 1/6 of reasoning tokens, same result. Reserve thinking for pure-logic tasks (KV math, benchmark debugging, log analysis), never for prose.

### 3.2 Home Assistant integration

Home Assistant's built-in OpenAI Conversation integration doesn't support OpenAI-compatible third-party endpoints, so I use **[Extended OpenAI Conversation](https://github.com/jekalmin/extended_openai_conversation)** (HACS custom repository) — a fork that adds function calling for HA services and works with any OpenAI-compatible API. It has no YAML configuration: everything is set through the UI.

**Setup:**

1. Install via HACS (custom repository) or copy `extended_openai_conversation` into `<config>/custom_components`, then restart HA.
2. Settings → Devices & Services → Add Integration → **Extended OpenAI Conversation**:
   - **Base URL:** `http://[your-mac-studio-ip]:8000/v1`
   - **API key:** the oMLX API key
   - **Name:** anything (default `ChatGPT`)
   - Leave API version / organization empty — oMLX doesn't need them.
3. Edit the entry's options (the "Conversation" sub-entry) and set the conversation parameters:
   - **Model:** `Qwen4-35B-A3B-oQ3e-mtp:voice`
   - **Temperature:** `0.1` (lower than the `:voice` profile's 0.3 — HA's value overrides the profile)
   - **Top P:** `0.9`
   - **Max tokens:** `150` (voice answers are short; the profile measured 150 tokens in 2.74 s)
4. Settings → Voice assistants → your assistant → **Conversation agent** tab → select **Extended OpenAI Conversation**. Expose the entities you want the agent to control (Settings → Voice assistants → Expose).

The `:voice` profile disables thinking for fast, deterministic voice responses — measured: 0.3 s for a simple answer vs 3.6 s with thinking on. The temperature is set lower than the profile's 0.3 on purpose: HA voice commands are precise instructions ("turn on the living room light", "what's the value of sensor Y"), so a low temperature avoids misinterpretations, while a higher one would make the agent sound like a robot repeating the same answer. For the full Assist pipeline setup (STT, TTS, wake word), see the [official Home Assistant documentation](https://www.home-assistant.io/docs/voice_assistant/).

This replaces the cloud-based OpenAI conversation agent with your local oMLX server. Commands now resolve in ~500 ms instead of ~2,000 ms, and no voice data leaves your house.

### 3.3 n8n workflows

Since oMLX exposes a standard OpenAI-compatible REST API, any n8n workflow node that previously used OpenAI API can be reconfigured to point at your local endpoint. So you have just to create another OpenAI credential with the base URL set to `http://[your-mac-studio-ip]:8000/v1` instead of the default OpenAI `https://api.openai.com`, specify the API key and replace all the credentials in the “AI Agent” or “LLM Chain” node.

**Centralized model configuration.** 
Since models are costantly updated with an incredible frequency, rather than hardcoding model names in every workflow, I store all model configuration in a single **n8n data table** ("AI Models config"). Each workflow reads this table filtered by `provider=oMLX`, then picks the right model per role:

| Column | Value | Role |
|---|---|---|
| `agent` | `Qwen4-35B-A3B-oQ3e-mtp:router` | Orchestrator → deterministic routing |
| `message` | `Qwen4-35B-A3B-oQ3e-mtp` | Chat messages → base model |
| `voice` | `Qwen4-35B-A3B-oQ3e-mtp:voice` | Voice assistant → low-latency profile |
| `embedding` | `bge-m3-mlx-8bit` | Embeddings for RAG workflow ingest and query |
| `rag` | `Qwen4-35B-A3B-oQ3e-mtp:rag` | RAG answer generation |

When I change the model, I edit one row — every workflow updates automatically. No need to touch individual workflow nodes.

**Why these five roles.** The roles emerged from how the workflows actually interface with the model:

- **`agent`** — for any workflow where I use an **AI Agent node** and the model must **route between different tools/skills**. The `:router` profile (temperature 0.0, thinking off) gives deterministic, fast classification — exactly what a router needs. Examples already covered by a trick on this site: [Build a personal AI for your home — with a private knowledge base](../personal-ai-private-knowledge-base), [House Sitter Chatbot](../housesitter-chatbot).
- **`message`** — for workflows that use the **Message to Agent** pattern, where the model handles general chat and reasoning rather than routing. The base model (thinking enabled) is better suited for tasks that benefit from reasoning. Examples: the [AI shopping assistant v2](../ai-shopping-assistant-v2), [AI Bill Assistant](../ai-bill-assistant), [Public transport schedule](../public-transport-schedule)... and others.
- **`voice`** — planned but not yet used in n8n workflows.
- **`embedding`** — the RAG workflow uses this for both ingest (from MongoDB) and query (from user questions). The `bge-m3-mlx-8bit` model produces 1024-dimensional normalized vectors, compatible with Qdrant's Cosine distance. No profile needed: it's a separate embedding model, not a variant of the chat model. See the [Build a personal AI for your home — with a private knowledge base](../personal-ai-private-knowledge-base) article for the full RAG setup updated with local models.
- **`rag`** — the RAG workflow uses this for generating answers grounded on retrieved documents. The `:rag` profile (temperature 0.2, thinking off) balances fidelity to retrieved chunks with natural language, and works with two tools: Qdrant for retrieval and Calculator for arithmetic. See the [Build a personal AI for your home — with a private knowledge base](../personal-ai-private-knowledge-base) article for its usage.

### 3.4 Hermes agent

Hermes is a local chatbot/agent that runs as a gateway on an LXC container. It uses oMLX as its LLM provider.

**Configuration:**

In Hermes config (`~/.hermes/config.yaml`):
```yaml
model:
  default: Qwen4-35B-A3B-oQ3e-mtp
  # provider base_url points at oMLX: http://[your-mac-studio-ip]:8000/v1

agent:
  max_turns: 150
  reasoning_effort: medium

compression:
  enabled: true
  threshold: 0.6
  target_ratio: 0.25
```

**Context and skills.** Hermes loads many skills into memory, which consumes context window space. Tune your context window accordingly, disable skills you don't need, and choose only the profiles required for your use case. This keeps responses fast and leaves room for the conversation.

Hermes can also mix providers: some of my Hermes profiles use OpenRouter instead of oMLX, demonstrating that the same agent can route different tasks to different LLM backends.

Currently I use Hermes mainly as a case study for multi-agent orchestration, but the main production agents still run on n8n.


### 3.5 Development tools

If you use AI-assisted development tools (OpenCode, Cursor, WSL Code, etc.), add oMLX as
a provider in your tool's configuration. For OpenCode, add to your config file:

```json
{
  "providers": {
    "omlx": {
      "type": "openai-compatible",
      "settings": {
        "baseUrl": "http://[your-mac-studio-ip]:8000",
        "apiKey": "your-api-key"
      }
    }
  }
}
```

I use the `:writer` profile (0.65, thinking off) as the default for OpenCode — it's the profile I validated for prose and everyday tasks, and it keeps responses fast. Since I use OpenCode mainly as an agentic harness (as I said before, Hermes is just a case study for now), the base model with reasoning is reserved for the subagents that need it, on demand. The right profile depends on the task, not on the tool.

Now every chat, every code completion, every document analysis runs through your Mac Studio.
Your code — which might contain proprietary logic or internal APIs — never touches a cloud
server.



## The honest truth about cost

Let's be clear: if you look only at the numbers, local inference **does not pay for itself**. A used 32 GB Mac Studio cost me **€1,200** (a 64 GB model goes for €2,500+, if you can find one).

Against a Claude Code subscription — **€20/month, every month, with intensive use** — that Mac Studio breaks even in roughly **5 years**. Against occasional use of frontier models through OpenRouter (say, DeepSeek 4.1 Light at a fraction of a cent per thousand tokens), it'd take well over 10 years. I don't consider running costs since they're just about **€30–40 per year** in electricity.

And here's the thing: **nobody can predict five years** in AI. At the current pace, barely five months. The technology that's state-of-the-art today will look like a toy by the time that Mac Studio pays for itself — if it ever does.

So who chooses a local inference server? Not for the savings. They do it for **privacy** (data stays in the house), **reliability** (no API quotas, no rate limits, no ToS changes), and **control** (pick any model, any quantization, swap without vendor lock-in). The hardware is the price of admission — and for most people, that price is already sunk in the always-on machine they run anyway.

What the local server *does* buy you is freedom. And that's worth more than any break-even calculation.




## Step 4: Enjoy

Your private LLM server is now running 24/7, serving all your home's AI agents: workflows run without API quotas, simple chat messages are answered in milliseconds; complex ones that require reasoning or tool use are obviously slower than cloud frontier models... but in any case your data never leaves your house.

Experiment with different models, create new profiles for specific tasks, and enjoy the freedom of a truly local AI infrastructure. The server is always ready — your models are always loaded — and your data stays where it belongs: in your house.

---

Even if I'll try to keep all this pages updated, products change over time, technologies evolve... so some use cases may no longer be necessary, some syntax may change, some technologies or products may no longer be available.

Remember to make a backup before modifying configuration files and consult the official documentation if any concept is unclear or unfamiliar.

*Use this guide under your own responsibility.*

If this pages have been helpful, you can

<a href="https://www.buymeacoffee.com/moreno.sirri" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

<sub>This work and all the contents of this website are licensed under a **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**.
You can distribute, remix, adapt, and build upon the material in any medium or format, <u>for noncommercial purposes only by giving credit to the creator</u>. Modified or adapted material must be licensed under identical terms.
You can find the full license terms [here](https://creativecommons.org/licenses/by-nc-sa/4.0/?ref=chooser-v1)</sub>
