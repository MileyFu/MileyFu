# Miley Fu

Director of Developer Relations at [Olares](https://github.com/beclab/Olares) · [CNCF Ambassador](https://www.cncf.io/people/ambassadors/?_sft_lf-country=cn&p=miley-fu) · Founding team, [WasmEdge](https://github.com/WasmEdge/WasmEdge)

[Talks and speaker profile](https://sessionize.com/mileyfu/) · [LinkedIn](https://www.linkedin.com/in/mileyfu/) · [X](https://x.com/MileyFu) · [Technical writing](https://www.olares.com/blog/author/miley-fu/)

**If you switch AI tools tomorrow, what happens to everything your assistant remembers?**

I work on open-source AI that people can run and maintain on hardware they control. At Olares, I lead developer relations for a self-hosted personal cloud and local AI operating system. Before that, I spent more than six years on the founding team of WasmEdge, a WebAssembly runtime in the Linux Foundation ecosystem.

I also bring developers together through GOSIM, Kubernetes Community Days and hands-on meetups. I write in English and Chinese.

## Own Your AI · work I’m exploring

How can a teacher, a nonprofit or a small team keep an assistant working after an upgrade, a price change or a switch to another provider? One test I’d like to make routine is to back up an assistant on one computer, restore it with a different tool and check what it still knows.

I want to publish open tools and plain-language guides that anyone can use without buying a particular product.

- **Can it run here?** Measure memory use, speed and task accuracy on everyday machines, including laptops without a dedicated GPU.
- **What can I take with me?** Keep source documents, instructions, skills and agent memory in formats a person can inspect. Flag what a migration leaves behind.
- **Who can keep it running?** Give the next maintainer a way to test an upgrade, restore a backup and recover from a failed migration, with instructions in English and Chinese.

## Technical work

### [What two memory systems remembered about the same project](https://www.olares.com/blog/agent-memory-mempalace-vs-hindsight/)

I gave MemPalace and Hindsight the same fictional kitchen renovation brief and connected each to Hermes Agent. MemPalace retrieved the original note. Hindsight’s planning response treated a delivery date as proof that the cabinets had arrived. That small difference matters when someone is about to book an installer.

For me, a useful migration test has to check whether a person can still trace a claim to the original sentence.

### [A small local classifier for 77 kinds of support requests](https://www.olares.com/blog/unsloth-fine-tuning-olares/)

I used LoRA to fine-tune Qwen3.5-2B on a machine with a 24 GB GPU, evaluated it in JupyterLab and exported a 1.22 GiB model for llama.cpp.

| Evaluation | Result |
| --- | --- |
| BANKING77 test set, 3,080 examples | Accuracy rose from 51.23% to 91.82% after fine-tuning |
| Separate 154-example pilot | 146 correct with bf16 and 145 with the 4-bit GGUF export |

The pilot changed both precision and inference engine. The file size tells us how much to download. Measuring the RAM and time needed to finish a task on a laptop is a separate experiment.

### [WasmEdge, Rust and WebAssembly](https://www.cncf.io/blog/2023/10/30/rust-webassembly-building-infrastructure-for-large-language-model-ecosystems/)

At WasmEdge I worked with developers on how to package and run AI workloads across different environments. Sam Liu and I wrote about the runtime architecture. In a [local TinyLlama demo](https://www.youtube.com/watch?v=RH_oQJjYZHE&t=2161s), I walked through inference with Wasm and Rust.

## Open-source leadership and mentoring

| Community | My role |
| --- | --- |
| [KubeCon + CloudNativeCon, Open Source Summit and AI_dev China 2024](https://www.cncf.io/announcements/2024/06/11/cloud-native-computing-foundation-and-linux-foundation-release-line-up-for-kubecon-cloudnativecon-open-source-summit-ai_dev-china-2024/) | Program co-chair with Paco Xu and keynote speaker. Our committee of more than 55 reviewers evaluated 522 proposals for a bilingual program. |
| [Kubernetes Community Days Beijing 2025](https://www.cncf.io/wp-content/uploads/2025/04/KCD-Beijing-2025-Transparency-Report-.pdf#page=14) | [Lead organizer](https://github.com/cncf/kubernetes-community-days/issues/608) and speaker on AI and Rust. The event brought together 39 speakers for 31 sessions, with 316 in-person check-ins. |
| [Linux Foundation LFX Mentorship, 2025](https://github.com/WasmEdge/WasmEdge/issues/3986) | Co-mentor with Michael Yuan and Vivian Hu on a WasmEdge project to translate CNCF videos into Japanese, from timestamped transcripts to spoken technical terms. |
| GOSIM | Lead organizer for the open-source AI conference, including work on GOSIM AI Paris. |
| FOSDEM | Helped organize the WebAssembly track. |
| [Open-source AI and WebAssembly meetups](https://github.com/second-state/meetups) | Helped organize events in Singapore and Silicon Valley. I also organize meetups on MCP and AI agents. |

## Selected talks

- **My Calling in Open Source Technology** · Keynote at [KubeCon + CloudNativeCon China 2024](https://www.cncf.io/wp-content/uploads/2024/10/KC24CN_Transparency_Report.pdf#page=4).
- **[Building Serverless AI Workflows with Wasm + Rust](https://www.youtube.com/watch?v=RH_oQJjYZHE)** · From a Discord bot to local inference. The TinyLlama demo starts at 36:01.
- **[Orchestrating Real-Time Multimodal AI Agents with Rust](https://www.youtube.com/watch?v=xmslOz2vq08)** · How speech recognition, language models and voice synthesis can be replaced independently.
- **[Scaling AI with Wasm and Edge Computing](https://www.youtube.com/watch?v=6K4wY5DZCeY)** · A lightning talk about moving inference closer to users.

Other speaking engagements include Open Source Summit Japan, KubeDay Singapore, CloudDay Italy, DevRelCon, Kubernetes Community Days in Beijing and Shenzhen, and AWS User Group events. [Speaker bio and contact](https://sessionize.com/mileyfu/)

## Writing and translation for CNCF

- [RustCoder and AI-assisted Rust learning](https://www.cncf.io/blog/2025/01/10/rustcoder-ai-assisted-rust-learning/) · With Vivian Hu
- [Building infrastructure for LLMs with Rust and WebAssembly](https://www.cncf.io/blog/2023/10/30/rust-webassembly-building-infrastructure-for-large-language-model-ecosystems/) · With Sam Liu
- [Inside the Open Source AI Meetup in Beijing](https://www.cncf.io/blog/2023/07/26/explore-open-source-ai-infra-for-large-language-models-highlights-from-the-open-source-ai-meetup-beijing/)
- [A ChatGPT-powered code reviewer for open-source projects](https://www.cncf.io/blog/2023/06/06/a-chatgpt-powered-code-reviewer-bot-for-open-source-projects/)
- [Introducing the Wasm landscape](https://www.cncf.io/blog/2023/09/06/introducing-the-wasm-landscape/) · Chinese translation with Vivian Hu

---

If you run an AI assistant on your own hardware, I’d like to hear what happened the last time you moved it. [Get in touch](https://www.linkedin.com/in/mileyfu/) or [invite me to speak](https://sessionize.com/mileyfu/).
