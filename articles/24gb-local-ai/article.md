# A 24 GB GPU Replacing Midjourney, Runway, Suno, ElevenLabs, Otter and Harvey for Paid Work?

![Olares One at Christmas](00-cover.png)

Say an online store operator sends you 100 product photos. They want a square listing, a lifestyle shot and a vertical ad for each product. At 30 seconds per image, you’re looking at **2.5 hours of work j**ust to check the labels.

It’s easy to spend a weekend squeezing another 10 tokens per second out of Ollama. Put a client on the other end and the question changes. **How much work can you get approved in an hour?**

We tried local alternatives to Midjourney, Runway, Suno, ElevenLabs, Otter on [Olares One](https://www.olares.com/one), a machine with a 24 GB RTX 5090 Laptop GPU and 96 GB of RAM. On that same GPU, I tested **Muse Glimmer 1.5**, putting roughly **450,000 words** of **public court records** into one prompt. (Jump to the last section/ Section 6 to see)

We build [Olares OS](https://github.com/beclab/Olares). It’s free, open source and [runs on compatible hardware you may already own](https://www.olares.com/docs/manual/get-started/install-olares).

## 1. E-commerce photos. Batch product shots into paid deliverables

We spoke with a producer who makes product images in bulk for a large roster of paying online retailers. The 100-product order is an example. Here’s the workflow he shared.

Take a bottle of shampoo. In the **1:1 listing**, the label needs to be readable at thumbnail size. In the **3:4 lifestyle shot**, the bottle might sit on a shower shelf. In the **9:16 ad**, it needs to leave room for a headline. Try getting all three by cropping the same photo.

In the ComfyUI setup shared by **[kkcomfy.art](https://kkcomfy.art/)**, MiniCPM-V 4.5 identifies the product, colors and logo and proposes a scene. [MiniCPM5 2B](https://huggingface.co/openbmb/MiniCPM5-2B) extracts the prompt, copy and text placement. [MiniMax H3 Image](https://www.olares.com/blog/minimax-h3-image-local/) uses the original photo as a reference for all three layouts. Each output is about six megapixels.

![Olares One and three product ad layouts](01-layouts.jpg)

I ran MiniMax H3 Image on Olares One with a single product image of the device itself. It generated all three layouts, text included, at about 4.2 MP each.

![MiniMax H3 Image generation history](02-h3-history.jpg)

All generated locally on Olares One itself, including the typography. The individual images took 27–35 seconds each at 2K. You can put a vision-language model in front of the image generator to read each product photo and turn the client’s brief into layout-specific prompts.

**Get one product approved in all three layouts before you run the folder.** Check the logo, the exact text, the cap color and the number of items in the pack. If a customer sees a two-pack and receives one bottle, the store has a returns problem.

It's possible to have 300 files generated and still be one ad short. To test your QA setup, copy the batch, delete one SKU’s vertical ad, and drop in a duplicate of another SKU’s export (either under a _v2 name or renamed to the missing SKU). The file count remains perfect. 

Point OpenCode at the order sheet and export folder via Olares CLI. Have it cross-check every SKU against the brief, run a quick hash check for duplicate files, and sort the verified sets into per-store folders. It should flag the exact missing ad to rerun—before you send the wrong batch to a client.

**How to find a buyer.** Look for a store running vertical ads where the headline covers the product or the top of the bottle gets cut off. Send the owner a screenshot of that specific ad.

The headline in your vertical ad covers the product name. Can you send over the original photo? I can do a paid trial on one product with a square listing, a lifestyle shot and a vertical ad with space for the headline. One round of changes is included.

**Quote per approved set.** Time the trial from opening the source file to exporting the last revision. Multiply your hands-on hours by your target hourly rate, then add direct costs and a share of setup time. 

**Check where the ads will run.** The [H3 Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image/blob/main/LICENSE) and [H3 video](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) community licenses exclude the US, EU, UK and South Korea. That restriction extends to displaying outputs there. For those markets, get separate permission or choose a model that covers the campaign.

## 2. AI video (Runway). Cut render time in half by drafting at 480p

[![Two puppies sharing a strawberry cake](03-preview.jpg)](03-puppies.mp4)

[Watch the 15-second video (MP4)](03-puppies.mp4)

A 15-second vertical short. Two puppies, one slice of strawberry cake. FlowStudio on Olares OS allows you to gen videos with just a prompt, eliminating the complex set up of comfy UI

Turn up the sound on [this five-second kitchen clip](https://www.olares.com/benchmarks/models/minimax-h3). A man waves and says hello. MiniMax H3 generated the picture and stereo audio together. We timed this clip separately from the puppy video.

Using FastH3 v2 NVFP4 in ComfyUI, we measured **39.1 seconds at 480p** and **92.9 seconds at 720p**, from submitting the prompt to saving the MP4 with stereo audio. One run at each resolution.

Suppose a client needs one five-second shot and you’ve budgeted ten attempts.

**10 takes at 720p** → 15 min 29 sec of estimated render time

**9 drafts at 480p + 1 take at 720p** → 7 min 25 sec of estimated render time

That’s **about eight minutes saved** if the first 720p take works. These are estimates for sequential renders. Changing resolution can change the shot, so budget for a retry and get the client to approve the final take.

### A five-second brief to try

Locked camera, close-up of a cold soda can on a kitchen counter. A hand reaches in during the first two seconds. The tab snaps open on second three. Hold on the rising bubbles for the last two seconds. A sharp click, then a soft fizz. No music.

Use the drafts to check the moment the click lands. For a longer shot, [15 seconds at 480p used 19.88 GiB](https://www.olares.com/benchmarks/evaluations/text-to-video), barely more than the 18.84 GiB for five seconds at 720p. At 720p, the 10- and 15-second runs moved some weights into system RAM.

![FastH3 v2 VRAM use at 480p and 720p](04-fasth3.png)

FastH3 v2 on Olares One fit a 15-second 480p clip in 24 GB of VRAM. At 720p, the 10- and 15-second runs also used system RAM.

## 3. Ad music (Suno). Score the same 30-second video two ways

Your client already has a finished video. The logo appears at 28 seconds. The song they picked gets interesting at 31.

In [Olares Music Studio](https://www.olares.com/docs/use-cases/music-studio), open **Create**, choose **Instrumental**, set the duration to **Fixed** and enter **30 seconds**. Try these two briefs against the same edit.

A. Bright garage pop, 120 BPM, 4/4. Dry drums, rubbery bass, handclaps. Drop to a single bass hit at 28 seconds. Let it ring out.

B. Minimal house, 120 BPM, 4/4. Soft kick, muted synth, no lead over the narration. Resolve to one warm chord at 28 seconds.

Why 120 BPM? Each beat lasts half a second. A bar of four beats lasts two seconds. **The logo lands at the start of bar 15.** Check the actual waveform for drift and trim it in the editor.

Send the client two previews synced to their video. Include one revision, the selected WAV and the finished MP4 in the quote. They can pick a track without opening an editor.

The [ACE-Step 1.5 XL-SFT model card](https://huggingface.co/ACE-Music/acestep-v15-xl-sft) allows commercial use of generated music. Check rights to any material you supply. For a vocal example, listen to [“When the Lights Go Green”](https://www.olares.com/blog/music-studio/), which we made from existing lyrics.

## 4. Voiceovers (ElevenLabs). Dub one demo in English, Japanese and Korean

Sell this to a software company that already has a localized website and uses the same English demo on every page.

Start with a 15-second screen recording. Get the translated scripts approved, then record each line separately. For a file-sharing app, the timing sheet could be this simple.

**0–4 sec · Select the folder** “Choose the folder you want to share.”

**4–10 sec · Set permissions** “Give your client view-only access.”

**10–15 sec · Send the link** “Copy the link and send it.”

Try [Qwen3-TTS CustomVoice](https://www.olares.com/docs/use-cases/qwen3-tts) with Aiden for English, Ono_Anna for Japanese and Sohee for Korean. If the Japanese line runs past the click, shorten that line with a native speaker. You can leave the rest of the recording alone.

**Deliver three timed WAV files and a pronunciation sheet** for product names. Keep the sheet. The next time the interface changes, you already have the voices, the timing and the approved terms.

We used [Breeze TTS 2](https://www.olares.com/docs/use-cases/breeze-tts) for our dialogue demo. Its [self-hosted license](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE) requires separate written permission for commercial voiceovers. The three-language job above is a proposed workflow using [Qwen’s Apache-2.0 model](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice).

## 5. Meeting notes (Otter). Keep private meeting note from frontier AI labs

**For confidential meetings, a recording stays on your server while words may go to a third party.** That happens when a local app transcribes a call and sends the full transcript to a cloud model for the summary.

A law firm discussing an acquisition, math researchers discussions or a clinic documenting a consultation may need things stay private. With Olares Note, start with a meeting recording. Get a speaker-labeled transcript, a summary, and action items. Click a timestamp to hear exactly what was said.

Behind the scene, [Speakrs](https://www.olares.com/market/app/market.olares/audiospeakrsdiarv3) labels each speaker’s turns. [Qwen3-ASR](https://www.olares.com/market/app/market.olares/audioqwen3asrv3) transcribes the recording. Word-level timestamps link the text back to the audio. [Hy-MT2](https://www.olares.com/market/app/market.olares/llamacpphymt218bggufv3) can translate the transcript before Qwen3.8-27B extracts decisions and action items.

![Local meeting transcription workflow](05-meeting.png)

Local meeting transcription on Olares One pairs speaker labels with word-level timestamps so you can check who agreed to each action item.

Each step can run locally. Check the endpoints and logs, and decide who can access the files and how long to keep them.

## What fits in 24 GB of VRAM?

The [music app](https://www.olares.com/market/app/market.olares/acestepmusicv3) alone requests 20 GiB of VRAM. Expect to run one heavy job at a time. **No shared Python environment.**

[Olares OS](https://github.com/beclab/Olares) isolates each app’s dependencies and schedules GPU access, so you can switch from rendering a video to scoring it without spending the afternoon fixing Python packages.

With [Olares Router](https://www.olares.com/docs/use-cases/olares-router), you can pin transcription and summarization to local models by name. Even if you switch your default chatbot to the cloud, your client’s transcript stays with the local model.

![Local AI benchmarks across four devices](06-benchmarks.png)

Local AI benchmarks compare Olares One, Mac Studio M5 Max, DGX Spark and GTR9 Pro. Only the first two have FastH3 video results.

**[93 tokens/s](https://www.olares.com/benchmarks/evaluations/llm-speed-qwen3.8-27b)** is Qwen3.8-27B generating text for a single request. Transcription speed is a separate measurement. **[12 seconds](https://www.olares.com/benchmarks/evaluations/text-to-image)** is one 1024 × 1024 image with Qwen-Image-2.1 Base after loading. The three catalog layouts use H3 Image at a much higher resolution.

The chart shows 78 seconds for eight sampling steps in a five-second 720p video test. The separate [kitchen benchmark](https://www.olares.com/benchmarks/models/minimax-h3) timed the entire job, from prompt to saved MP4, at 92.9 seconds.

*Chart data adapted from [Olares Benchmarks](https://www.olares.com/benchmarks/), December 2026, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).* [Different inference engines and quantizations](https://www.olares.com/benchmarks/methodology)

## Bonus

## 6. Legal & Long-Doc Review. The same 24 GB GPU reads 40 court documents in one prompt

I ran [Muse Glimmer 1.5 30B](https://www.olares.com/benchmarks/models/muse-glimmer-1.5-30b) locally on Olares One with a **1M-token context window**. We fed it the text of 40 public court documents from three lawsuits. The prompt came to **888,953 tokens**.

![Glimmer context setting and live GPU reading](07-terminal.png)

An earlier run of the same 888,953-token prompt on Olares One. The startup logs show the 1M context setting. The live GPU reading shows 19,282 MiB in use.

(Glimmer can also [read charts, locate controls in screenshots and use tools through the Lares agent](https://www.olares.com/blog/muse-glimmer-1-5-30b/). In a separate [text benchmark](https://www.olares.com/benchmarks/evaluations/llm-speed-muse-glimmer-1.5-30b) on Olares One, four concurrent requests delivered **278.86 tokens/s combined**.)

I asked Glimmer to fact-check one sentence against the court records.

“An August ruling means that all grants for every plaintiff in all three cases have been reinstated.”

I asked for a timeline for each lawsuit and a page or docket entry for every major finding. Glimmer rejected the claim. It found no single ruling that restored every grant across all three lawsuits.

### Why did that take 28 minutes and 42 seconds?

The cache was empty. Basalt spent **25 minutes and 33 seconds** reading the 888,953 input tokens. Generating 4,028 tokens, including reasoning, took another **3 minutes and 9 seconds**.

In our [shorter prompt tests](https://www.olares.com/benchmarks/evaluations/llm-speed-muse-glimmer-1.5-30b) on Olares One, the median wait for the first token was **0.20 seconds at 1K** input tokens and **17.84 seconds at 64K**. Those tests requested just one token with DFlash-2 speculative decoding on. We turned it off for the court records.

Then I asked three follow-ups in the same chat, each with a 90-word limit and a request for citations. Basalt reused over 99% of the input each time. The times below are for complete replies.

**1. “In the sixteen-state case, what happened to the emergency request for a temporary restraining order?”**

**32.62 seconds.** Glimmer found a withdrawal it had missed in the first timeline. The states withdrew their request on April 8. The court recorded it on April 9. You can check [docket entries #58 and #59](https://clearinghouse.net/case/46341/).

**2. “In the same case, what did the government request on June 20 about the Phase Two delay claims? Does this archive show it was granted?”**

**22.54 seconds.** Glimmer found the [motion to dismiss (#148)](https://clearinghouse-umich-production.s3.amazonaws.com/media/doc/161492.pdf#page=1) and no order granting it in the archive. It got the [September 2 pretrial date (#172)](https://litigationtracker.law.georgetown.edu/wp-content/uploads/2025/11/American-Public-Health-Association_2025.10.09_APPENDIX-TO-DEFENDANTS-OPENING-BRIEF-VOLS.-I-II.pdf#page=110) right but grouped #149 and #162 together as objections to dismissal. [Entry #149](https://litigationtracker.law.georgetown.edu/wp-content/uploads/2025/11/American-Public-Health-Association_2025.10.09_APPENDIX-TO-DEFENDANTS-OPENING-BRIEF-VOLS.-I-II.pdf#page=105) says “Opposition as to Motion to Expedite.” It challenged the June 26 deadline.

**3. “In the UC researchers’ case, which agencies did the partial-stay motion cover in the Ninth Circuit’s August 21 order? What happened on August 19 concerning NSF, and why didn’t the court address it?”**

**18.71 seconds.** Glimmer correctly named EPA and NEH. It found the government’s August 19 request to include NSF in a supplemental filing and pointed to [page 4, footnote 3](https://clearinghouse-umich-production.s3.amazonaws.com/media/doc/162717.pdf#page=4) for the court’s explanation.

“Because the government has not moved for NSF to join that motion, we do not address the request here.”

![Thakur v. Trump, page 4, footnote 3](08-court.png)

Thakur v. Trump, August 21, 2025. On page 4 of the docket copy, footnote 3 explains why the court left NSF out.

Those three spot checks covered two of the three lawsuits.

For clients who ban cloud uploads, local long-context is about querying 40 confidential files in seconds, with page-level citations you can verify.

Stay tuned for more on my Glimmer 1.5/ 1 million context test. Let me know if you have testing design suggestions.

## So Can 24 GB replace the stack?

Yes for small studios as long as you run one heavy job at a time, draft at lower resolutions, and check commercial licenses before pitching a client. You don't need most of those monthly subscriptions and stop burning cloud credit every time you revise.

### Try yourself:

**Already have a GPU? Check out the f**ree, open-source **[Olares OS](https://www.olares.com/docs/manual/get-started/install-olares)** to save yourself the complex local AI setup.

**Want it ready out of the box?** See the full hardware specs and [December 2026 benchmarks](https://www.olares.com/benchmarks/) for **Olares One** (24 GB VRAM / 96 GB RAM) → \[[Explore Olares One](https://shop.olares.com/products/olares-one)\]
