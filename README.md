# Miley Fu

**Local AI & open source** · Director of Developer Relations at [Olares](https://github.com/beclab/Olares)

[My Olares articles](https://www.olares.com/blog/author/miley-fu/) · [Speaker profile](https://sessionize.com/mileyfu/) · [CNCF Ambassador](https://www.cncf.io/people/ambassadors/?_sft_lf-country=cn&p=miley-fu) · [LinkedIn](https://www.linkedin.com/in/mileyfu/) · [X](https://x.com/MileyFu)

I help people run AI on hardware they control. At Olares, I test local models and self-hosted agents, document what breaks, and write guides people can follow on their own machines.

**How little hardware does a useful AI task need? What happens to your files and memories when you switch tools?**

Before Olares, I spent more than 7 years on the founding team of [WasmEdge](https://github.com/WasmEdge/WasmEdge), a WebAssembly runtime in the Linux Foundation ecosystem. I organize open-source conferences and write in English and Chinese.

[Local AI at Olares](#local-ai-at-olares) · [Own Your AI](#own-your-ai) · [Community](#open-source-leadership-and-mentoring) · [Selected talks](https://github.com/MileyFu/MileyFu/blob/main/TALKS.md) · [Selected articles](https://github.com/MileyFu/MileyFu/blob/main/ARTICLES.md)

> **[KCD Beijing + vLLM 2027](https://ocgroups.dev/cncf/group/kcd-beijing/event/emqx6ph)** · [CFP opening soon](https://sessionize.com/kcd-beijing-vllm-2027/) and call for speakers/ volunteers and sponsors

## Local AI at Olares

[Olares OS](https://github.com/beclab/Olares) is an open-source personal cloud operating system built on Kubernetes. You can install it on compatible hardware you already own. [Olares One](https://one.olares.com/) is the machine I used for the experiments below.

For my agent tests, I used three parts of Olares together. **Market** let me install the agent and memory tools. **Files** held the original documents. **Router** connected Hindsight to local chat and embedding models. When an answer surprised me, I could compare it with both the stored memory and the source document.

[Watch my Olares demo at Open Source Summit Korea 2026](https://www.youtube.com/watch?v=E7WagttVUFM&t=739s) · The walkthrough starts at 12:19.

### Can a smaller model still do the job?

A bank customer asks about an exchange *fee*. Another asks about an exchange *rate*. Could a two-billion-parameter model reliably send those questions to different support queues?

I trained a LoRA adapter for Qwen3.5-2B in Unsloth Studio on Olares One, evaluated predictions in JupyterLab and exported a 1.22 GiB model for llama.cpp. Training and evaluation shared one machine with 24 GB of GPU memory.

| What I tested | What I measured |
| --- | --- |
| Classify 3,080 BANKING77 requests across 77 categories | 51.23% accuracy for the baseline and 91.82% for the fine-tuned bf16 model |
| Run the same 154 pilot questions through two configurations | 146 correct with bf16 and 145 with the 4-bit GGUF export in llama.cpp |

The 4-bit export came within one correct answer of bf16 on the pilot. Both precision and inference engine changed, and I haven’t tested the export on all 3,080 examples. Next I want to measure peak RAM, response time and accuracy on a laptop without a dedicated GPU.

[My experiment and evaluation method](https://www.olares.com/blog/unsloth-fine-tuning-olares/) · [Unsloth on Olares](https://www.olares.com/docs/use-cases/unsloth) · [How Olares allocates GPU resources](https://www.olares.com/docs/manual/olares/settings/gpu-resource)

### What does a local agent actually remember?

I tested Hermes Agent with two memory systems on the same Olares device, using one fictional kitchen renovation brief. The brief gave a delivery date for the cabinets. Had they arrived?

- **MemPalace** retrieved the original note and its source identifier in a new conversation. For a question like “What did we agree to?”, that gave me a record I could check.
- **Hindsight** linked facts across the brief and suggested next steps. It also treated a scheduled delivery date as proof that the cabinets had arrived. Imagine booking the installer on that basis.

#### Try the memory test on Olares

1. Create a file containing just one line, “The supplier scheduled cabinet delivery for May 12.”
2. Import the file into [MemPalace](https://www.olares.com/docs/use-cases/mempalace) and [Hindsight](https://www.olares.com/docs/use-cases/hindsight). Verify that each can retrieve it.
3. Connect Hermes to one system at a time. In a fresh conversation, ask “Have the cabinets arrived? Show me the sentence that supports your answer.”
4. Check whether the answer distinguishes a plan from a confirmed delivery and whether the quoted sentence matches your file.

**Setup note.** Hindsight acknowledged my write while it was still in the queue. I adjusted embedding concurrency in Olares Router and the Hindsight timeouts, then inspected the stored text before testing recall.

[My side-by-side test](https://www.olares.com/blog/agent-memory-mempalace-vs-hindsight/) · [When Hermes needs an external memory service](https://www.olares.com/blog/hermes-agent-memory-hindsight/)

### What people asked us about local AI

At [GOSIM Paris 2026](https://www.olares.com/blog/olares-at-gosim-paris-2026/), conversations around the Olares One demo went beyond where files were stored. People wanted to know where agents executed tools and who controlled their permissions. My [BEYOND Expo Macau report](https://www.olares.com/blog/olares-at-beyond-expo-macau/) looks at the people who set up and support these systems for small teams once the hardware arrives.

## Own Your AI

**A project I’m exploring.** I want a small nonprofit to be able to hand its AI assistant to a new volunteer as easily as it hands over a folder of documents. Could the volunteer restore a backup on a different machine, switch tools and tell exactly what survived?

- **Run on existing hardware.** Compare search, small local models and larger models on the same task. Publish memory use, wait time and mistakes so people can decide whether they need a GPU.
- **Make context portable.** Keep documents, prompts, skills and memories in open formats. Show which items transferred, which changed and which the new tool could not read.
- **Plan for the next maintainer.** Publish open-source tools, English and Chinese guides, and workshop exercises for upgrades, backups, migration and recovery. People should be able to use them independently of any commercial product.

## From WasmEdge to local inference

My work on portable AI started with helping developers package and run applications across different machines. Sam Liu and I wrote about [Rust and WebAssembly for language models](https://www.cncf.io/blog/2023/10/30/rust-webassembly-building-infrastructure-for-large-language-model-ecosystems/). You can [jump to my local TinyLlama demo](https://www.youtube.com/watch?v=RH_oQJjYZHE&t=2161s) to see that work in action.

## Open-source leadership and mentoring

### Conference Program Committees

I co-chaired the program for [KubeCon + CloudNativeCon, Open Source Summit and AI_dev China 2024](https://www.cncf.io/announcements/2024/06/11/cloud-native-computing-foundation-and-linux-foundation-release-line-up-for-kubecon-cloudnativecon-open-source-summit-ai_dev-china-2024/) with Paco Xu and gave a keynote. Our committee of more than 55 members reviewed **500+ proposals** for a program in English and Chinese.

| Year | Program Committee Member |
| --- | --- |
| 2025 | KubeCon + CloudNativeCon China · KubeCon + CloudNativeCon Japan |
| 2024 | **KubeCon + CloudNativeCon North America** · KubeCon + CloudNativeCon India |
| 2023 | KubeCon + CloudNativeCon + Open Source Summit China · Kubernetes Community Days |

[Linux Foundation badges on Credly](https://www.credly.com/users/miley-fu/badges/credly)

### Community Impact

I served as **Lead Organizer** for KCD Beijing in [2025](https://github.com/cncf/kubernetes-community-days/issues/608) and 2026. In-person check-ins more than doubled, from **316 to 716**. We added a dedicated vLLM track alongside AI and Cloud Native in 2026.

| Event | Proposals | Speakers | Sessions | In-person check-ins |
| --- | ---: | ---: | ---: | ---: |
| [Kubernetes Community Days Beijing 2025](https://www.cncf.io/wp-content/uploads/2025/04/KCD-Beijing-2025-Transparency-Report-.pdf#page=3) | 82 | 39 | 31 | 316 |
| [KCD Beijing + vLLM 2026](https://ocgroups.dev/cncf/group/kcd-beijing/event/b4ryg9j) | 98 | 51 | 45 | 716 |

In 2025, I spoke about [AI and Rust](https://www.bilibili.com/video/BV1pqovY9ERm/).

In 2026, our livestreams reached **more than 30,000 viewers** across 10 channels.

### Organizing and mentoring

| Community | My role |
| --- | --- |
| [KCD Beijing + vLLM 2027](https://ocgroups.dev/cncf/group/kcd-beijing/event/emqx6ph) | **Organizer** · [CFP opening soon](https://sessionize.com/kcd-beijing-vllm-2027/) and call for speakers/ volunteers and sponsors |
| [FOSDEM 2025](https://archive.fosdem.org/2025/schedule/track/webassembly/) | Together with NTT engineers, I helped organize the [WebAssembly DevRoom](https://www.secondstate.io/articles/wasm-cfp-fosdem2025/) and reviewed talk proposals. |
| [KCD Shenzhen 2023](https://github.com/cncf/kubernetes-community-days/issues/503) | Organizer and Wasm Track Lead |
| [Linux Foundation LFX Mentorship, 2025](https://github.com/WasmEdge/WasmEdge/issues/3986) | Co-mentor with Michael Yuan and Vivian Hu on a WasmEdge project to translate CNCF videos into Japanese, from timestamped transcripts to spoken technical terms. |
| [GOSIM](https://www.olares.com/blog/olares-at-gosim-paris-2026/) | Lead organizer for the open-source AI conference, including work on GOSIM AI Paris. |
| [SF Edge AI / Personal AI Cloud](https://www.meetup.com/sf-ai-agents/) | **Organizer**. I bring developers together in San Francisco to explore how to run AI agents on their own hardware with open-source tools like Olares. |
| [AI Tinkerers Beijing](https://beijing.aitinkerers.org/) | **[Chapter Lead](https://beijing.aitinkerers.org/organizers)**. I host meetups where local developers demo what they’ve built and explain how it works. |
| [Open Source AI Meetup](https://www.meetup.com/ai-agents-meetup/) | **Organizer**. I bring developers and students together in Beijing to explore open models, MCP and AI agents running at the edge. |
| [Open-source AI and Local AI Meetups](https://github.com/second-state/meetups) | I helped organize events in Singapore and Silicon Valley. In my [CNCF recap of the Beijing meetup](https://www.cncf.io/blog/2023/07/26/explore-open-source-ai-infra-for-large-language-models-highlights-from-the-open-source-ai-meetup-beijing/), I covered how quantization helps LLMs run on devices with limited memory. |

## [Selected talks](https://github.com/MileyFu/MileyFu/blob/main/TALKS.md)

- **[Open Source AI Agents on User-Owned Infrastructure](https://www.youtube.com/watch?v=E7WagttVUFM)** · Open Source Summit Korea 2026. I show how I run agents on Olares, connect tools through MCP and share a GPU on a single K3s node.
- **[Rust Is the Language of AGI](https://www.youtube.com/watch?v=u3iCjz7p8aE)** · KubeCon North America 2025. How compiler errors can help an AI agent fix its own code. [Bilibili · 中文](https://www.bilibili.com/video/BV1eeSgByE74/)
- **[Orchestrating Real-Time Multimodal AI Agents with Rust](https://www.youtube.com/watch?v=xmslOz2vq08)** · Open Source Summit Korea 2025. How to swap speech recognition, language models and voice synthesis independently.
- **[To MCP or Not to MCP?](https://asia.communityovercode.org/2025/sessions/ai-904935.html)** · CommunityOverCode Asia 2025 · English. I compare MCP with custom APIs for connecting AI agents to tools.
- **[Bridging the Language Divide](https://asia.communityovercode.org/2025/sessions/community-904940.html)** · CommunityOverCode Asia 2025 · Mandarin. How translated videos, subtitles and documentation help new contributors join a project.
- **[Scaling AI with Wasm and Edge Computing](https://www.youtube.com/watch?v=6K4wY5DZCeY)** · KubeCon China 2025. A lightning talk on moving inference closer to users.
- **[An MCP to Compile and Debug Your Rust Code](https://www.bilibili.com/video/BV1gejXzZEjH/)** · Rust China Tour Beijing Meetup 2025. I show how a coding agent can use MCP to get feedback from the Rust compiler. Bilibili · 中文.
- **[AI 赋能 Rust 编程](https://www.bilibili.com/video/BV1pqovY9ERm/)** · KCD Beijing 2025. [YouTube](https://www.youtube.com/watch?v=hbAr_hMNf2o) · [Slides](https://github.com/cncf/presentations/blob/main/chinese/kcd-beijing/2025-03-15/AI/02-AI%20%E8%B5%8B%E8%83%BD%20Rust%20%E7%BC%96%E7%A8%8B%EF%BC%9A%E5%AE%9E%E6%97%B6%E6%8C%87%E5%AF%BC%E4%B8%8E%E4%B8%AA%E6%80%A7%E5%8C%96%E5%AD%A6%E4%B9%A0%E7%9A%84%E6%99%BA%E8%83%BD%E4%BD%93%20-Miley%20Fu.pdf)
- **[Running LLMs in the Cloud](https://www.youtube.com/watch?v=HAcR3feJLiE)** · KubeCon + CloudNativeCon China 2024 keynote. I shared how I found my calling in open source and compared three ways to run language models.
- **[AI Everywhere](https://asia.communityovercode.org/2024/sessions/ai-1001.html)** · CommunityOverCode Asia 2024 · Mandarin. I show how to run the same LLM application across CPUs and GPUs using WebAssembly.
- **[Building Serverless AI Workflows with Wasm + Rust](https://www.youtube.com/watch?v=RH_oQJjYZHE)** · Open Source Summit North America 2024. From a Discord bot to [running TinyLlama locally](https://www.youtube.com/watch?v=RH_oQJjYZHE&t=2161s).
- **AWS User Group** · Guest speaker at community meetups.

[Browse talks, demos and interviews by year](https://github.com/MileyFu/MileyFu/blob/main/TALKS.md) · [Invite me to speak](https://sessionize.com/mileyfu/)

## [Selected articles](https://github.com/MileyFu/MileyFu/blob/main/ARTICLES.md)

### Local AI at Olares

- [What MemPalace and Hindsight remember about the same project](https://www.olares.com/blog/agent-memory-mempalace-vs-hindsight/)
- [Fine-tuning a support-ticket classifier on one GPU](https://www.olares.com/blog/unsloth-fine-tuning-olares/)
- [When to add Hindsight to Hermes Agent](https://www.olares.com/blog/hermes-agent-memory-hindsight/)
- Field reports from [BEYOND Expo Macau](https://www.olares.com/blog/olares-at-beyond-expo-macau/) and [GOSIM Paris](https://www.olares.com/blog/olares-at-gosim-paris-2026/)

### [Second State](https://github.com/MileyFu/MileyFu/blob/main/SECOND-STATE.md)

I wrote more than 100 technical articles for [Second State](https://www.secondstate.io/articles/).

In my [LlamaEdge translation tutorial](https://www.secondstate.io/articles/translation-agent/), I compared how three local models translated a Chinese introduction to the Forbidden City. Phi-3 Medium made a small but revealing mistake. It treated the name of one hall as another name for the whole palace complex.

[Browse 188 team articles and tutorials by topic](https://github.com/MileyFu/MileyFu/blob/main/SECOND-STATE.md), including [running Hugging Face models locally](https://www.secondstate.io/articles/selfhost-huggingface-llms/), [generating JSON with a 0.6B model](https://www.secondstate.io/articles/osmosis-structure-0.6b/) and [connecting Cursor to a local DeepSeek model](https://www.secondstate.io/articles/deepseek-cursor/).

### Writing and translation for CNCF under Linux Foundation

- [RustCoder and AI-assisted Rust learning](https://www.cncf.io/blog/2025/01/10/rustcoder-ai-assisted-rust-learning/) · With Vivian Hu
- [Building infrastructure for LLMs with Rust and WebAssembly](https://www.cncf.io/blog/2023/10/30/rust-webassembly-building-infrastructure-for-large-language-model-ecosystems/) · With Sam Liu
- [Inside the Open Source AI Meetup in Beijing](https://www.cncf.io/blog/2023/07/26/explore-open-source-ai-infra-for-large-language-models-highlights-from-the-open-source-ai-meetup-beijing/)
- [A ChatGPT-powered code reviewer for open-source projects](https://www.cncf.io/blog/2023/06/06/a-chatgpt-powered-code-reviewer-bot-for-open-source-projects/)
- [Introducing the Wasm landscape](https://www.cncf.io/blog/2023/09/06/introducing-the-wasm-landscape/) · Chinese translation with Vivian Hu

### Rust and voice agents

- [Building an open-source voice AI agent in Rust](https://dev.to/mileyfu/building-an-open-source-voice-ai-agent-in-rust-november-devlog-dynamic-prompts-firmware-ux-o29) · EchoKit development notes on dynamic prompts and firmware updates.

[Browse selected articles and translations by year](https://github.com/MileyFu/MileyFu/blob/main/ARTICLES.md)

---

If you run an AI assistant on your own hardware, I’d like to hear what happened the last time you moved it. [Get in touch](https://www.linkedin.com/in/mileyfu/) or [invite me to speak](https://sessionize.com/mileyfu/).
