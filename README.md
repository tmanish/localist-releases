<p align="center">
  <img src="assets/localist-icon.png" width="128" height="128" alt="Localist app icon">
</p>

<h1 align="center">Localist</h1>

<p align="center">Your gateway to local AI models.</p>

> **About this repository:** this is where Localist's releases and updates are published, along
> with its user guide. Localist's source code is private and isn't published here.

Localist puts capable AI models on your Mac and keeps them there. Ask a question from the menu
bar, let the apps you use share the same model, and never send a word to the cloud. There's no
account and no subscription, and once a model is on your Mac, you don't need an internet
connection.

It also takes care of the part nobody wants to think about. AI models need a lot of memory, so
Localist wakes a model when you ask, puts it to sleep when you're done, and steps aside when your
other apps need the room. When it does something on its own, it tells you why.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/localist-cockpit-dark.png">
    <img src="assets/localist-cockpit.png" width="760" alt="The Localist Cockpit: a memory dial, speed and heat, connected apps, the models on deck, and what Localist did on its own">
  </picture>
</p>

## What you can do with it

- **Ask from the menu bar.** Click the Localist icon, type a question, and watch the answer
  appear. Ask a follow-up, or stop it mid-sentence.
- **Share one model across your apps.** Apps that work with Localist use the model that's
  already on your Mac. They don't each download their own, and your text never goes to a server.
- **Ask about pictures.** Apps can show Localist a screenshot, a chart, or a photo of a receipt
  and ask questions about it.
- **Check on your Mac at a glance.** The menu bar shows how much memory your other apps have
  left, how quickly answers are coming, and whether your Mac is running warm.
- **Chat in a full window.** Pick what you need done, such as looking at an image or thinking
  something through, and Localist picks the model. Drop in a photo to ask about it.
- **Ask about your documents.** Drop a PDF, Word or text file into Chat. A long one isn't cut
  off: Localist finds the parts that answer each question, by what they mean and not only the
  words they share with it.
- **Teach a model your domain (Hybrid RAG + LoRA).** Index documents, OpenAPI/Proto/GraphQL/SQL
  specs, git repositories, and CSV/TSV/JSONL datasets into local Collections for instant cited
  answers (`[1]`), then fine-tune a lightweight on-device LoRA adapter you can use in Chat or
  serve to coding apps on `127.0.0.1:42042/v1`.
- **Remember across chats—or go off the record.** Local Memory indexes your past chats, pinned
  notes, documents, and images on the Neural Engine with `[m1]` citations and one-click forget,
  while **Temporary chat** (`⇧⌘N`) skips Memory, chat history, and disk caches completely.
- **Use it from your coding app.** Point Claude Code, Xcode, VS Code, Zed or any app that speaks
  the OpenAI or Anthropic Messages format at Localist for chat, agentic tool use, edits and
  completion as you type. [CODING.md](CODING.md) has the steps.
- **Choose your models.** Download others, switch which one apps get, and remove the ones you
  don't need.
- **Get your memory back in one click.** Put the model to sleep whenever you like. It wakes
  again the next time something asks.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/localist-menu-bar-dark.png">
    <img src="assets/localist-menu-bar.png" width="340" alt="Localist in the menu bar, showing the model, free memory, speed and heat">
  </picture>
  <img src="assets/localist-quick-question.png" width="340" alt="A quick question answered in the Localist menu">
</p>

## It looks after your Mac

- **Wakes when you need it.** A model loads the moment you or an app asks, and goes back to
  sleep after five quiet minutes, giving its memory back.
- **Your apps come first.** If memory runs low, the model steps aside before anything else
  slows down. Requests wait their turn and pick up again when there's room.
- **Leaves room to spare.** Localist stays within a safe share of your memory—about 9.6 GB (60%)
  on a 16 GB Mac, scaling automatically up to 70–75% with larger KV conversation caches on 24 GB,
  32 GB, and 48 GB+ Macs.
- **Easy on battery and heat.** Work that can wait pauses while you're on battery or when your
  Mac gets hot.
- **Explains itself.** Every automatic step comes with a plain reason, like "Put Qwen 3.5 to
  sleep after 5 quiet minutes."

## Models

The Models page pins **Best Pick** for your Mac's memory tier first (`16 GB`, `24 GB`, `32 GB+`, and `48 GB+`), then lists tested chat models by measured output speed across a 40-model catalog spanning Google, Alibaba, Mistral, Meta, NVIDIA, DeepSeek, IBM, Microsoft, Ornith, and Thinking Machines Lab. A **Tested** badge means that exact variant ran in Localist on a 24 GB Apple silicon Mac. Untested models follow in order of published upstream MMLU-Pro accuracy where available. Each card shows its estimated fit.

| Model | Made by | Good at |
|---|---|---|
| Gemma 4 (E4B, 12B, 26B MoE, 31B) | Google | Writing, reasoning, tool calling, and questions about pictures. 12B is the default pick on 24 GB Macs. |
| Qwen 3.5 & Qwen 3.8 (4B–35B) | Alibaba | Everyday questions, pictures, coding, and step-by-step thinking. 9B is the default on 16 GB Macs; 27B on 32 GB+ Macs. |
| Ministral 3, Magistral & Devstral | Mistral | Fast chat, vision, structured reasoning, and multi-file software engineering agents (3B–24B). |
| Llama 3.1, 3.2 & 3.3 | Meta | General-purpose instruction following, coding, and tool use from 3B up to 70B (48 GB+ Macs). |
| Nemotron 3 Nano, Bolt & Cascade 2 | NVIDIA | High-throughput hybrid Mamba-MoE chat, reasoning, and long-context tool calling. |
| DeepSeek-R1-Distill (8B, 14B, 32B) | DeepSeek | Dedicated chain-of-thought math, logic, and code reasoning. |
| Granite 4 | IBM | Quick, focused answers and writing with a light memory footprint. |
| Ornith 1.5 | Ornith AI | Coding and work that takes many steps with tools, with speculative decoding. Text only. |
| Inkling 2 Mini | Thinking Machines Lab | New downloads use Q2 (9.14 GB) on 16 GB Macs and IQ3_XXS (11.66 GB) on Macs with 24 GB or more. Choose **Add vision · 639 MB** on the model card to ask about screenshots and photos. Text, images and the reply share 2,048 tokens. |
| Qwen3 Embedding | Alibaba | Not a chat model: it finds the parts of long documents that answer a question. |

Choose **Download** on a card, or browse Hugging Face and paste a supported model page
into **Models → Add from link**. For a public MLX text model outside the catalog, choose **Check compatibility** to see its download size and tool support. Localist downloads the pinned model files and verifies them.
[Browse Hugging Face](https://huggingface.co/models)

Smaller versions are there for Macs with less memory to spare. On 16–24 GB Macs one chat model is
awake at a time (with the small embedding model beside it when there's room), while 32 GB+ Macs
can keep two models warm side by side. Qwen 3.5 and Ornith also carry a small helper that guesses
the next word, so code completion comes about 1.6 times as fast.

## Teach your model: Hybrid RAG + On-Device LoRA

Localist pairs **local hybrid retrieval (RAG)** with **on-device LoRA fine-tuning and teacher distillation**, so a model can both *cite exact passages* from changing documents and *permanently internalize* your system specifications, schemas, terminology, and dataset conventions—without sending proprietary code or data off your Mac.

### 1. Collections & Hybrid Retrieval (Instant Grounding)

- **Structured ingestion:** Add Markdown, PDFs, Word documents, system specifications (OpenAPI/Swagger YAML & JSON, Protocol Buffers `.proto`, GraphQL schemas, SQL DDL), local git repositories pinned at `HEAD` (respecting `.gitignore`, skipping lockfiles and vendored trees, and chunking along file and symbol boundaries), or tabular datasets (`.csv`, `.tsv`, `.jsonl`, `.ndjson` loaded into typed SQLite tables alongside row passages).
- **BM25 + dense vector fusion:** Queries run SQLite FTS5 BM25 lexical search alongside 1,024-dimensional dense embeddings (`Qwen3 Embedding`) and fuse rankings via Reciprocal Rank Fusion (RRF). Answers cite exact source passages inline (`[1]`, `[2]`), while numeric questions over imported tables run deterministic SQL aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`).
- **Source staleness tracking:** Each collection maintains a deterministic fingerprint over its indexed sources and passages, flagging trained models automatically when underlying specs or datasets change.

### 2. On-Device LoRA Fine-Tuning with Teacher Distillation

- **MLX rank-16 LoRA & DoRA adapters across 6 model families:** Fine-tunes Low-Rank Adaptation (**LoRA**) matrices (`rank = 16`, `scale = 2.0`, AdamW with `weightDecay = 0.01` and cosine warmup/decay) directly on Apple silicon Unified Memory across **Gemma 4** (12B & 31B), **Qwen 3 / 3.5 / 3.8** (4B–32B), **Ministral 3 & Devstral**, **Llama 3.1 / 3.2 / 3.3**, **DeepSeek-R1-Distill**, and **Granite 4**—automatically picking the best trainable base model for your Mac's RAM tier (`Qwen 3.5 9B` on 16 GB, `Gemma 4 12B` on 24 GB, `Qwen 3.8 27B` on 32 GB+). Resulting adapters are compact (~20–90 MB) and stored separately from base weights.
- **Multi-stage domain curriculum:** Automatically extracts API contracts, endpoints, and schema definitions (`.spec`), code signatures (`.signature`), structural heading-to-body pairs (`.pair`), multi-column supervised dataset mappings (`.csv`/`.tsv`/`.jsonl`), and grounded synthetic Q&A—preserving `<think>…</think>` trajectories on reasoning models so chain-of-thought capability stays intact.
- **Catastrophic-forgetting protection:** Before gradient updates, Localist scores training prompts against the frozen base model to capture teacher token log-probabilities, combining supervised cross-entropy on domain answers with teacher logit distillation (KL regularization) so general coding, instruction following, and tool calling don't degrade.
- **Foreground-aware training:** Runs inside `LocalistService` with upfront duration, step, and adapter-size estimates. Training pauses on battery by default and automatically checkpoints and yields the GPU whenever foreground Chat needs to answer—resuming seamlessly from the last step afterward.

### 3. `<100 ms` Adapter Hot-Swap & Serving to Coding Apps

- **First-class custom models:** Trained models appear at the top of **Models** under **Customized on this Mac** (`<Name> · Custom`) with trained/updated version stamps (`v1`, `v2`, …), optional standing system instructions, and side-by-side base vs. custom evaluation.
- **Zero-reload hot-swap:** Switching between a base model and any of its custom adapters (`localist/<slug>`) swaps only the low-rank adapter tensors onto the already-loaded base weights in memory in `<100 ms`, keeping per-adapter KV prompt caches isolated.
- **OpenAI + Anthropic APIs & server-side RAG:** Enable **Share with coding apps** on a custom model to serve `localist/<slug>` at `http://127.0.0.1:42042/v1/chat/completions` and `http://127.0.0.1:42042/v1/messages` (Claude Code, Continue, Cline, Cursor, Zed, Xcode, or OpenAI and Anthropic SDKs)—or make it the default behind `auto`. When **Auto-ground with collection (RAG)** is enabled, Localist injects top hybrid-search `<collection>` passages and standing system instructions *server-side* on every API call, giving external coding agents both fine-tuned weights and live retrieval with zero client configuration. Apps can also query shared collections directly via `POST /hub/v1/collections/search`.

## Long-term Memory & Temporary Chat

- **Local cross-session Memory:** When enabled, Chat indexes past conversations, pinned notes, attached document chunks, and downscaled images (with Vision OCR and local image captions) in `~/Library/Application Support/Localist/Agent` (`0600` user-only permissions). Sentence embeddings run on the Apple Neural Engine (Core ML) alongside SQLite FTS5 so relevant context surfaces across sessions with inline `[m1]` citations and one-click cascading forget.
- **Temporary chat (`⇧⌘N`):** Opens an off-the-record session that neither reads nor writes Memory, skips chat history persistence, and keeps KV conversation caches strictly in RAM.

## Privacy

What you type and every answer stay on your Mac. Nothing about you or how you use the app is
collected. Localist goes online only to download the models you choose from Hugging Face (where
their makers publish them) and to check GitHub once a day for app updates.

Only apps on your Mac can talk to Localist. Other computers on your network can't reach it, and
neither can the websites you visit. [PRIVACY.md](PRIVACY.md) spells out what Localist keeps on
your Mac and for how long.

## Requirements

- An Apple silicon Mac. Localist is designed for 16 GB of unified memory or more. We tested this release on a 24 GB Mac. Testing on a physical 16 GB Mac is pending.
- macOS 27 or later.
- Disk space for the models you download. The default model takes about 6 GB.

## Download and install

1. [Download Localist](https://github.com/tmanish/localist-releases/releases/latest/download/Localist.dmg)
   (always the latest version), or pick a file from [Releases](https://github.com/tmanish/localist-releases/releases/latest).
2. Open it and drag Localist to the Applications folder.
3. Open Localist from Applications and pick your first model. Localist suggests one for each
   family that fits your Mac, and shows the download size and how much memory it needs before
   you choose. Download it, then try a question while you're still in the welcome window.

Localist lives in the menu bar, not the Dock. If you close the window during the download, it
keeps going, and the menu bar shows how far along it is.

macOS lets you know that Localist added a background item. That's the part that keeps your
model ready for your apps, even when the menu is closed. You can turn it off any time in
System Settings ▸ General ▸ Login Items & Extensions.

Each release is signed with the developer's Apple Developer ID and notarized by Apple. Localist
keeps itself up to date: it checks for a new version once a day, downloads it in the
background, and installs it when it next restarts, after checking the developer's signature.
You can make it ask first in Settings.

## For app makers

Localist gives your app a capable AI model with no server to run, no API key and no cost per
request, and your users' text never leaves their Mac. It speaks both the OpenAI Chat Completions
API (`/v1/chat/completions`) and the Anthropic Messages API (`/v1/messages`), at one local address:

```
http://127.0.0.1:42042/v1
```

The official OpenAI and Anthropic SDKs for Python and JavaScript—as well as Claude Code—work as
they are once you point them there, and so do tools that let you set a custom server address.
Streaming, extended thinking, tool calling, JSON that follows a schema, questions about images,
completion as you type (`/v1/completions`), text embeddings for search (`/v1/embeddings`),
automatic Google TurboQuant long-context KV cache compression (`~2.6×` smaller KV memory),
cross-session prefix cache sharing within your app, shared custom LoRA models (`localist/<slug>`
with optional server-side RAG), and direct hybrid collection search (`/hub/v1/collections/search`)
all work. [DEVELOPERS.md](DEVELOPERS.md) has examples in Python, JavaScript, Swift and curl,
the model names to ask for, and what to expect when Localist is busy.

## Help

- [User guide](HELP.md)
- [Coding apps](CODING.md)
- [Privacy](PRIVACY.md)
- [For developers](DEVELOPERS.md)
- In the app: click the gear in the Localist menu, then choose Help, Privacy, Use with Coding
  Apps, or For Developers.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/tmanish/localist-releases/issues).
Please describe the problem rather than attaching anything private.
