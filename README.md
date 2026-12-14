# Miley Fu

I work on a question that comes up whenever I show someone a local AI demo. **Will it run on the computer I already have?**

I lead developer relations at [Olares](https://github.com/beclab/Olares). Before that, I worked with the [WasmEdge](https://github.com/WasmEdge/WasmEdge) community on running AI applications with Rust and WebAssembly. I’m interested in making open-source AI practical for people who want to keep their files on their own machines and can’t buy a new GPU.

[CNCF Ambassador](https://www.cncf.io/people/ambassadors/#:~:text=Miley%20Fu) · [LinkedIn](https://www.linkedin.com/in/mileyfu/) · [X](https://x.com/MileyFu)

## Local AI experiments

**[How small can a useful classifier be?](https://www.olares.com/blog/unsloth-fine-tuning-olares/)**

I used a 24 GB GPU to fine-tune Qwen3.5-2B to classify support requests across 77 categories. On 3,080 BANKING77 test examples, accuracy rose from 51.23% to 91.82%. I then compared the fine-tuned model with a 1.22 GiB export on a separate pilot set.

| Same 154 requests | Correct |
| --- | ---: |
| Fine-tuned model, bf16 | 146 |
| 4-bit GGUF in llama.cpp | 145 |

The two setups differed by one correct answer on this small sample. Both the precision and the inference engine changed. My next experiment would measure peak RAM, latency and accuracy on a laptop with no dedicated GPU.

**[What does a personal agent actually remember?](https://www.olares.com/blog/agent-memory-mempalace-vs-hindsight/)**

I gave two memory systems the same kitchen renovation brief and connected each to Hermes Agent. MemPalace retrieved the original note. Hindsight’s planning response turned a scheduled delivery into a claim that the cabinets had arrived. That’s why I want a way to check a memory against the sentence it came from.

## Open-source leadership

- **[KubeCon + CloudNativeCon China 2024](https://www.cncf.io/announcements/2024/06/11/cloud-native-computing-foundation-and-linux-foundation-release-line-up-for-kubecon-cloudnativecon-open-source-summit-ai_dev-china-2024/)** · I co-chaired the program with Paco Xu. Our committee of more than 55 reviewers evaluated 522 submissions for a program in English and Chinese.
- **[WasmEdge and open-source AI meetups](https://github.com/second-state/meetups)** · I helped organize developer gatherings in Singapore and Silicon Valley. The archive includes talks and demos for people who couldn’t attend.

## Talks and demos

- [Building Serverless AI Workflows with Wasm + Rust](https://www.youtube.com/watch?v=RH_oQJjYZHE&t=2161s) · Jump to the local TinyLlama demo at 36:01.
- [Orchestrating Real-Time Multimodal AI Agents with Rust](https://www.youtube.com/watch?v=xmslOz2vq08) · How to swap speech recognition, language models, and voice synthesis independently.
- [Scaling AI with Wasm and Edge Computing](https://www.youtube.com/watch?v=6K4wY5DZCeY) · A lightning talk on running AI closer to users.

**A browser experiment** · [Feynman Friend](https://github.com/MileyFu/Feynman-Friend/blob/main/content.js#L187-L209) uses Chrome’s on-device Prompt API to turn a passage into a question you answer in your own words.

## Writing and translation for CNCF

- [RustCoder and AI-assisted Rust learning](https://www.cncf.io/blog/2025/01/10/rustcoder-ai-assisted-rust-learning/) · With Vivian Hu
- [Building infrastructure for LLMs with Rust and WebAssembly](https://www.cncf.io/blog/2023/10/30/rust-webassembly-building-infrastructure-for-large-language-model-ecosystems/) · With Sam Liu
- [Inside the Open Source AI Meetup in Beijing](https://www.cncf.io/blog/2023/07/26/explore-open-source-ai-infra-for-large-language-models-highlights-from-the-open-source-ai-meetup-beijing/)
- [A ChatGPT-powered code reviewer for open-source projects](https://www.cncf.io/blog/2023/06/06/a-chatgpt-powered-code-reviewer-bot-for-open-source-projects/)
- [Introducing the Wasm landscape](https://www.cncf.io/blog/2023/09/06/introducing-the-wasm-landscape/) · Chinese translation with Vivian Hu

---

**Trying to run AI on an older computer?** [Tell me](https://www.linkedin.com/in/mileyfu/) what you’re trying to do, what hardware you have, and where you got stuck.
