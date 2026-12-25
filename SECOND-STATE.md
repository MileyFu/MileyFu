# Second State writing and tutorials

[Miley Fu](https://github.com/MileyFu) · [Selected articles by year](https://github.com/MileyFu/MileyFu/blob/main/ARTICLES.md) · [Second State archive](https://www.secondstate.io/articles/)

At Second State, I wrote about how to run AI on hardware people already own. By my estimate, I wrote at least half of the posts in the archive. Many appeared without individual bylines.

## My writing and translations

- **[Building a translation agent on LlamaEdge](https://www.secondstate.io/articles/translation-agent/)**. I show how to translate a Chinese document into English locally with Llama 3, Gemma 2 and Phi-3 Medium, then compare the results.
- **[RustCoder and AI-assisted Rust learning](https://www.secondstate.io/articles/rustcoder/)**, with Vivian Hu. How a Rust tutor uses compiler feedback to help a learner fix code. [CNCF edition](https://www.cncf.io/blog/2025/01/10/rustcoder-ai-assisted-rust-learning/)
- **[Rust and WebAssembly infrastructure for LLMs](https://www.secondstate.io/articles/infra-for-llms/)**, with Sam Liu. How to give a language model access to external services through serverless functions. [CNCF edition](https://www.cncf.io/blog/2023/10/30/rust-webassembly-building-infrastructure-for-large-language-model-ecosystems/)
- **[Writing for readers and language models](https://www.secondstate.io/articles/llm-seo-guide/)**. How headings and structured data help people and search tools find a specific answer.
- **[CNCF 发布 Wasm 生态全景图](https://www.secondstate.io/articles/cncf-wasm-landscape/)**. Vivian Hu and I translated the [CNCF introduction to the Wasm landscape](https://www.cncf.io/blog/2023/09/06/introducing-the-wasm-landscape/) into Chinese.

## From the team archive

The sections below include work by me, colleagues and community contributors. Older tutorials use the tools and model versions available at the time.

[Local inference](#local-inference) · [Agents and coding tools](#agents-and-coding-tools) · [Model guides](#model-guides) · [Edge AI](#edge-ai) · [Rust and WebAssembly](#rust-and-webassembly) · [Cloud infrastructure](#cloud-infrastructure) · [Open source](#open-source)

## Local inference

- **Run a model locally** · [Hugging Face models on LlamaEdge](https://www.secondstate.io/articles/selfhost-huggingface-llms/) · [The run-llm.sh command line](https://www.secondstate.io/articles/run-llm-sh/) · [Create a GGUF file](https://www.secondstate.io/articles/convert-pytorch-to-gguf/)
- **Choose a runtime** · [LLMs at the edge with WasmEdge](https://www.secondstate.io/articles/wasmedge-ggml-plugin/) · [Llama 2 across different devices](https://www.secondstate.io/articles/fast-llm-inference/) · [Wasm as an LLM runtime](https://www.secondstate.io/articles/wasm-runtime-agi/)
- **Go beyond text** · [RAG and LLaVA in LlamaEdge](https://www.secondstate.io/articles/llamaedge-v-0.4.0/) · [LLaVA 1.6 Vicuna 7B](https://www.secondstate.io/articles/llava-v1.6-vicuna-7b/) · [FLUX.1 schnell on a MacBook](https://www.secondstate.io/articles/flux1/)
- **Try a small model** · [Generate JSON with Osmosis-Structure 0.6B](https://www.secondstate.io/articles/osmosis-structure-0.6b/) · [Gemma 3n E2B on device](https://www.secondstate.io/articles/gemma-3n-e2b/) · [Multilingual reasoning with SmolLM3 3B](https://www.secondstate.io/articles/smollm3/)

## Agents and coding tools

- **Private coding assistants** · [Local DeepSeek R1 with Cursor](https://www.secondstate.io/articles/deepseek-cursor/) · [Yi-Coder](https://www.secondstate.io/articles/yi-coder-cursor/) · [A GitHub pull request reviewer](https://www.secondstate.io/articles/chatgpt-github-pr-bot/)
- **Development workflows** · [Rewriting code in Rust with Claude Code](https://www.secondstate.io/articles/rewrite-in-rust/) · [Managing Claude skill dependencies](https://www.secondstate.io/articles/sandbox-claude-skills/) · [AI coding tools](https://www.secondstate.io/articles/2025-07-17-vibecoding-tools/)
- **Running assistants** · [Hardware for Clawdbot](https://www.secondstate.io/articles/clawdbot/) · [Agents on Ascend 910B](https://www.secondstate.io/articles/llm-agents-on-ascend/) · [Prompts for everyday tasks](https://www.secondstate.io/articles/slack-chatgpt-bot/)

## Model guides

| Model family or task | Setup guides |
| --- | --- |
| OpenAI | [gpt-oss](https://www.secondstate.io/articles/openai-gpt-oss/) |
| DeepSeek | [R1](https://www.secondstate.io/articles/deepseek-r1/) · [R1 Distill Qwen 1.5B](https://www.secondstate.io/articles/deepseek-r1-distill-qwen/) · [LLM 7B Chat](https://www.secondstate.io/articles/deepseek-llm-7b-chat/) · [Coder 6.7B](https://www.secondstate.io/articles/deepseek-coder-6.7b/) |
| Qwen | [Qwen3](https://www.secondstate.io/articles/qwen-3/) · [QwQ 32B](https://www.secondstate.io/articles/qwq-32b/) · [Qwen2.5 14B](https://www.secondstate.io/articles/qwen25/) · [Qwen2 7B Instruct](https://www.secondstate.io/articles/qwen2-7b-instruct/) · [Qwen1.5 0.5B](https://www.secondstate.io/articles/qwen1.5-0.5b-chat/) · [Qwen1.5 72B](https://www.secondstate.io/articles/qwen1.5-72b-chat/) |
| Llama | [Llama 4](https://www.secondstate.io/articles/llama-4/) · [Llama 3.1](https://www.secondstate.io/articles/llama-31-8b/) · [Llama 3 8B](https://www.secondstate.io/articles/llama-3-8b/) · [Llama 2](https://www.secondstate.io/articles/llama-2-models/) · [Code Llama](https://www.secondstate.io/articles/code-llama/) |
| TinyLlama | [Chat 1.1B v1.0](https://www.secondstate.io/articles/tinyllama-1.1b-chat-v1.0/) · [Chat 1.1B v0.3](https://www.secondstate.io/articles/tinyllama-1.1b-chat/) |
| Gemma | [Gemma 3](https://www.secondstate.io/articles/gemma-3/) · [Gemma 2 9B](https://www.secondstate.io/articles/gemma-2-9b/) · [Gemma 1.1 2B](https://www.secondstate.io/articles/gemma-1.1-2b-it/) · [Gemma 1.1 7B](https://www.secondstate.io/articles/gemma-1.1-7b-it/) · [Gemma 2B](https://www.secondstate.io/articles/gemma-2b-it/) · [Gemma 7B](https://www.secondstate.io/articles/gemma-7b-it/) · [CodeGemma 7B](https://www.secondstate.io/articles/codegemma-7b-it/) |
| Mistral | [Small 3](https://www.secondstate.io/articles/mistral-small/) · [Mixtral 8×7B](https://www.secondstate.io/articles/mixtral-8-7b/) · [Codestral 22B](https://www.secondstate.io/articles/codestral-22b-v0.1/) · [Mathstral](https://www.secondstate.io/articles/mathstral/) · [MistralLite](https://www.secondstate.io/articles/mistrallite/) |
| Mistral 7B Instruct | [v0.3](https://www.secondstate.io/articles/mistral-7b-instruct-v0.3/) · [v0.2](https://www.secondstate.io/articles/mistral-7b-instruct-v0.2/) · [v0.1](https://www.secondstate.io/articles/mistral-7b-instruct-v0.1/) |
| Phi and Orca | [Phi-3.5 Mini](https://www.secondstate.io/articles/phi-3-5-mini-instruct/) · [Phi-3 Mini 128K](https://www.secondstate.io/articles/phi-3-mini-128k/) · [Phi-2](https://www.secondstate.io/articles/phi-2/) · [Orca 2 13B](https://www.secondstate.io/articles/orca-2-13b/) |
| Yi | [Yi 1.5 9B](https://www.secondstate.io/articles/yi-1.5-9b-chat/) · [Yi 1.5 34B 16K](https://www.secondstate.io/articles/yi-1.5-9b-chat-16k/) · [Yi 34B](https://www.secondstate.io/articles/yi-34b/) · [OrionStar Yi 34B](https://www.secondstate.io/articles/orionstar-yi-34b-chat-llama/) |
| Japanese | [ELYZA Japanese Llama 2 7B](https://www.secondstate.io/articles/elyza-japanese-llama-2-7b/) · [CALM2 7B](https://www.secondstate.io/articles/calm2-7b-chat/) |
| More chat models | [InternLM 2.5 7B](https://www.secondstate.io/articles/internlm2_5-7b/) · [Baichuan2 13B](https://www.secondstate.io/articles/baichuan2-13b-chat/) · [SOLAR 10.7B](https://www.secondstate.io/articles/solar-10.7b-instruct-v1.0/) · [CausalLM](https://www.secondstate.io/articles/causallm-14b/) |
| OpenChat and Neural Chat | [OpenChat 3.5 0106](https://www.secondstate.io/articles/openchat-3.5-0106/) · [OpenChat 3.5](https://www.secondstate.io/articles/openchat-3.5/) · [Neural Chat 7B v3.3](https://www.secondstate.io/articles/neural-chat-7b-v3-3/) · [Neural Chat 7B v3.1](https://www.secondstate.io/articles/neural-chat-7b-v3-1/) |
| Zephyr and Starling | [StableLM 2 Zephyr 1.6B](https://www.secondstate.io/articles/stablelm-2-zephyr-1.6b/) · [Zephyr 7B](https://www.secondstate.io/articles/zephyr-7b/) · [Starling LM 7B](https://www.secondstate.io/articles/starling-lm-7b-alpha/) |
| Nous Hermes 2 Mixtral | [8×7B DPO](https://www.secondstate.io/articles/nous-hermes-2-mixtral-8x7b-dpo/) · [8×7B SFT](https://www.secondstate.io/articles/nous-hermes-2-mixtral-8x7b-sft/) |
| Dolphin | [2.6 Phi-2](https://www.secondstate.io/articles/dolphin-2.6-phi-2/) · [2.2.1 Mistral 7B](https://www.secondstate.io/articles/dolphin-2.2.1-mistral-7b/) · [2.2 Yi 34B](https://www.secondstate.io/articles/dolphin-2.2-yi-34b/) |
| Samantha | [Code Llama 34B](https://www.secondstate.io/articles/samantha-1.11-codellama-34b/) · [Mistral 7B](https://www.secondstate.io/articles/samantha-1.2-mistral-7b/) |
| Wizard | [WizardCoder Python 7B](https://www.secondstate.io/articles/wizardcoder-python-7b/) · [WizardLM Code Llama 34B](https://www.secondstate.io/articles/wizardlm-1.0-uncensored-codellama-34b/) · [Wizard Vicuna 13B](https://www.secondstate.io/articles/wizard-vicuna-13b/) |

## Edge AI

- **Raspberry Pi** · [Node.js on a Raspberry Pi](https://www.secondstate.io/articles/get-started-with-raspberry-pi-20200708/) · [树莓派上的高性能 Node.js 应用](https://www.secondstate.io/articles/get-started-with-raspberry-pi-zh/) · [Install Ubuntu on a Pi Zero](https://www.secondstate.io/articles/how-to-install-ubuntu-on-raspberry-pi/)
- **Live data** · [Inference on real-time streams with YoMo](https://www.secondstate.io/articles/yomo-wasmedge-real-time-data-streams/) · [Containers at the edge](https://www.secondstate.io/articles/wasmedge-sel4/)
- **TensorFlow** · [Deploy a model in production](https://www.secondstate.io/articles/tensorflow-model-in-production/) · [A WASI extension for TensorFlow](https://www.secondstate.io/articles/wasi-tensorflow/)
- **Computer vision** · [Image classification with MobileNet](https://www.secondstate.io/articles/faas-image-classification/) · [Face detection with MTCNN](https://www.secondstate.io/articles/faas-face-detection/) · [Image recognition in Node.js](https://www.secondstate.io/articles/artificial-intelligence/)
- **AI services** · [WebAssembly for AI services](https://www.secondstate.io/articles/ai-as-a-servide-on-webaasembly/) · [AI services in Node.js](https://www.secondstate.io/articles/face-detection-ai-as-a-service/) · [Image classification as a service](https://www.secondstate.io/articles/image-classification-as-a-service-in-node.js/) · [Tencent Cloud functions](https://www.secondstate.io/articles/tencent-tensorflow/)
- **Machine learning** · [K-means clustering and visualization](https://www.secondstate.io/articles/machine-learning/)

## Rust and WebAssembly

- **First steps** · [Learn Rust in a browser](https://www.secondstate.io/articles/how-to-learn-rust-without-installing-any-software/) · [Hello world in Rust](https://www.secondstate.io/articles/a-rusty-hello-world/) · [A first WebAssembly app](https://www.secondstate.io/articles/rust-and-webassembly/) · [WebAssembly in the browser](https://www.secondstate.io/articles/webassembly-in-the-browser/)
- **Performance** · [WebAssembly vs. native code](https://www.secondstate.io/articles/webassembly-vs-native-code/) · [Rust and Wasm performance](https://www.secondstate.io/articles/performance-rust-wasm/) · [SSVM benchmarks](https://www.secondstate.io/articles/ssvm-performance/) · [eBPF and Wasm](https://www.secondstate.io/articles/ebpf-and-webassembly-whose-vm-reigns-supreme/)
- **Rust tooling** · [WasmEdge Rust SDK](https://www.secondstate.io/articles/wasmedge-rust-bindings/) · [rustwasmc](https://www.secondstate.io/articles/rustwasmc/) · [排查 ssvmup 编译失败](https://www.secondstate.io/articles/faq-ssvmup-build-fail/) · [更新 Docker 镜像中的 ssvmup](https://www.secondstate.io/articles/faq-update-ssvmup-docker-image/)
- **Node.js setup** · [Configure Rust and Wasm](https://www.secondstate.io/articles/setup-rust-nodejs/) · [Call a Rust function](https://www.secondstate.io/articles/getting-started-with-rust-function/) · [在 Node.js 应用中调用 Rust 函数](https://www.secondstate.io/articles/get-started-with-rust-functions-in-node-zh/) · [Set up VS Code](https://www.secondstate.io/articles/getting-started-rust-nodejs-vscode/)
- **Node.js integration** · [Rust functions in Node.js](https://www.secondstate.io/articles/rust-functions-in-nodejs/) · [From Rust to Node.js via Wasm](https://www.secondstate.io/articles/talk-at-rust-meeting-20200622/) · [Call JavaScript from Rust](https://www.secondstate.io/articles/access-javascript-form-rust/)
- **Embedding JavaScript** · [WasmEdge for JavaScript developers](https://www.secondstate.io/articles/wasmedge-and-javascript/) · [Run JavaScript in Wasm](https://www.secondstate.io/articles/run-javascript-in-webassembly-with-wasmedge/) · [Embed JavaScript in Rust](https://www.secondstate.io/articles/embed-javascript-in-rust/)
- **Native extensions** · [Build JavaScript APIs with Rust](https://www.secondstate.io/articles/embed-rust-in-javascript/) · [Call native functions from JavaScript](https://www.secondstate.io/articles/call-native-functions-from-javascript/)
- **Go** · [WasmEdge for Go developers](https://www.secondstate.io/articles/wasmedge-and-golang/) · [Extend a Go app with Wasm](https://www.secondstate.io/articles/extend-golang-app-with-webassembly-rust/)
- **Deno** · [Rust and WebAssembly in Deno](https://www.secondstate.io/articles/deno-rust-and-webassembly/) · [Deno apps with WASI](https://www.secondstate.io/articles/deno-webassembly-rust-wasi/) · [Refresh the Deno cache](https://www.secondstate.io/articles/reload-deno-cache/)
- **Host resources** · [Access operating system resources](https://www.secondstate.io/articles/wasi-access-system-resources/) · [Run host commands](https://www.secondstate.io/articles/command-process/) · [SSVM storage](https://www.secondstate.io/articles/the-storage-interface-in-ssvm/)

## Cloud infrastructure

- **Containers** · [Manage Wasm apps with container tools](https://www.secondstate.io/articles/manage-webassembly-apps-in-wasmedge-using-docker-tools/) · [Kubernetes and kind](https://www.secondstate.io/articles/kind-wasmedge/) · [WasmEdge with Dapr](https://www.secondstate.io/articles/dapr-wasmedge-webassembly/)
- **Deployment** · [Server-side WebAssembly](https://www.secondstate.io/articles/why-webassembly-server/) · [AWS Lambda](https://www.secondstate.io/articles/webassembly-serverless-functions-in-aws-lambda/) · [Vercel](https://www.secondstate.io/articles/vercel-wasmedge-webassembly-rust/) · [Netlify](https://www.secondstate.io/articles/netlify-wasmedge-webassembly-rust-serverless/)
- **Serverless Rust** · [Write a first function](https://www.secondstate.io/articles/getting-started-with-function-as-a-service-in-rust/) · [Rust serverless challenge](https://www.secondstate.io/articles/serverless-functions-in-rust-challenge-one/) · [用 Rust 写 Serverless 函数](https://www.secondstate.io/articles/serverless-functions-in-rust-challenge-zh/)
- **Function inputs** · [Binary inputs and outputs](https://www.secondstate.io/articles/use-binary-data-as-function-input-and-output/) · [Combine text and binary arguments](https://www.secondstate.io/articles/mixing-text-and-binary-data-in-call-arguments/)
- **HTTP** · [Build a proxy](https://www.secondstate.io/articles/internet-of-functions-http-proxy/) · [Set up webhooks](https://www.secondstate.io/articles/internet-of-functions-webhooks/) · [Enable AJAX access on Tencent Cloud](https://www.secondstate.io/articles/tencentcloud-api-gateway-cors/)

## Open source

- **Community** · [WasmEdge joins CNCF](https://www.secondstate.io/articles/wasmedge-joins-cncf/) · [Women in open source](https://www.secondstate.io/articles/woman-in-open-source/) · [Developer Certificate of Origin](https://www.secondstate.io/articles/dco/) · [WasmEdge Security Slam](https://www.secondstate.io/articles/security-slam-with-wasmedge/)
- **Runtime releases** · [WasmEdge 0.12.1](https://www.secondstate.io/articles/wasmedge-0.12.1-released/) · [0.10.0](https://www.secondstate.io/articles/wasmedge-0.10.0-release/) · [0.9.1](https://www.secondstate.io/articles/wasmedge-0.9.1-release/) · [0.9.0](https://www.secondstate.io/articles/wasmedge-0.9.0-release/) · [0.8.2](https://www.secondstate.io/articles/wasmedge-0.8.2-release/) · [Documentation redesign](https://www.secondstate.io/articles/new-website-and-wasmedge-book/)
- **Mentoring in 2026** · [GSoC proposals and AI sandboxing](https://www.secondstate.io/articles/wasmedge-community-update-mar-26/) · [Spring LFX projects](https://www.secondstate.io/articles/lfx-mentorship-spring-2026/)
- **Mentoring in 2025** · [Summer LFX projects](https://www.secondstate.io/articles/lfx-mentorship-summer-2025/) · [Google Summer of Code](https://www.secondstate.io/articles/wasmedge-gsoc-2025/)
- **Mentoring in 2024** · [LFX spring](https://www.secondstate.io/articles/lfx-mentorship-spring-2024/) · [LFX fall](https://www.secondstate.io/articles/lfx-mentorship-fall-2024/)
- **Mentoring in 2023** · [Google Summer of Code](https://www.secondstate.io/articles/wasmedge-gsoc-2023/) · [LFX spring](https://www.secondstate.io/articles/lfx-mentorship-wasmedge-mar-2023/) · [LFX fall](https://www.secondstate.io/articles/lfx-mentorship-wasmedge-fall-2023/)
- **Earlier LFX projects** · [Spring 2022](https://www.secondstate.io/articles/lfx-mentorship-wasmedge-spring-2022/) · [Summer 2022](https://www.secondstate.io/articles/lfx-mentorship-wasmedge-summer-2022/) · [Fall 2022](https://www.secondstate.io/articles/lfx-mentorship-wasmedge-fall-2022/) · [Fall 2021](https://www.secondstate.io/articles/lfx-mentorship-wasmedge-fall-2021/)
- **Events in 2025** · [Edge AI and Rust voice agents at OSS Korea and KubeCon North America](https://www.secondstate.io/articles/ossummit-korea-and-kubecon-na-2025/) · [KubeCon China demos](https://www.secondstate.io/articles/kubecon-china-2025/) · [FOSDEM WebAssembly devroom](https://www.secondstate.io/articles/wasm-cfp-fosdem2025/)
- **Events in 2024** · [Video translation at KubeCon North America](https://www.secondstate.io/articles/kubeconna-2024/) · [KubeCon China](https://www.secondstate.io/articles/kubecon-hk-2024/) · [Wasm I/O and KubeCon Europe](https://www.secondstate.io/articles/wasmio-kubecon-eu-2024/)
- **Events in 2023** · [Open Source Summit Japan](https://www.secondstate.io/articles/open-source-summit-japan/) · [KubeCon North America](https://www.secondstate.io/articles/wasmedge-kubecon-na-2023/) · [WasmCon](https://www.secondstate.io/articles/wasmcon2023-talks/) · [Open Source Summit North America](https://www.secondstate.io/articles/webassembly-talks-at-open-source-summit-na-2023/) · [KubeCon Europe](https://www.secondstate.io/articles/webassembly-at-kubecon-eu2023/)
- **Events in 2022** · [KubeCon North America](https://www.secondstate.io/articles/wasmedge-kubecon-na-2022/) · [KubeCon Europe](https://www.secondstate.io/articles/cloud-native-wasm-day-eu-2022/)
