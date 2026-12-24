# Running an 889K-token prompt on a 24 GB laptop GPU

Muse Glimmer 1.5 30B missed a withdrawal on its first pass through 40 court documents. Asked directly about the same motion, it found the withdrawal in 32.62 seconds.

I work on [Olares OS](https://github.com/beclab/Olares). We ran these tests on an Olares One with an RTX 5090 Laptop GPU (24 GB VRAM) and 96 GB of system RAM.

[Read the full article with images and video](article.md) · [Timings (CSV)](timings.csv) · [LinkedIn edition](https://www.linkedin.com/pulse/24-gb-gpu-replacing-midjourney-runway-suno-elevenlabs-miley-fu-wvesc/)

## What changed after the first question?

I put 888,953 tokens from three lawsuits into one prompt for Muse Glimmer 1.5 30B, running on Basalt with a 1M-token context window and speculative decoding off. The first answer took **28 min 42 s**. Reading the prompt took 25 min 33 s. Generating 4,028 tokens, including reasoning, took the remaining 3 min 9 s.

For each follow-up, I asked for citations, capped the answer at 90 words and stayed in the same chat. Basalt reused over 99% of the input each time.

| Follow-up | Time to complete reply | What I could verify |
| --- | ---: | --- |
| What happened to the emergency request? | 32.62 s | The states withdrew it on April 8. The court recorded it on April 9. See [entries 58 and 59](https://clearinghouse.net/case/46341/). |
| Did the court grant the motion to dismiss? | 22.54 s | The model found the motion and no order granting it in the archive. It misclassified [entry 149](https://litigationtracker.law.georgetown.edu/wp-content/uploads/2025/11/American-Public-Health-Association_2025.10.09_APPENDIX-TO-DEFENDANTS-OPENING-BRIEF-VOLS.-I-II.pdf#page=105). It challenged the June 26 deadline. |
| Why did the court leave NSF out? | 18.71 s | The model located the explanation in [footnote 3 on page 4](https://clearinghouse-umich-production.s3.amazonaws.com/media/doc/162717.pdf#page=4). |

The first answer and the follow-ups had different output lengths. These timings cannot isolate the speedup from caching. The three checks cover two lawsuits and are too few to estimate accuracy.

![Earlier run showing the 1M context setting and live GPU memory use](07-terminal.png)

The 19,282 MiB reading is a snapshot from an earlier run of the same prompt. It doesn't establish peak memory use or how much of the KV cache was in system RAM.

## How much time does drafting at 480p save?

For a [five-second kitchen clip](https://www.olares.com/benchmarks/models/minimax-h3), FastH3 v2 NVFP4 in ComfyUI took **39.1 s at 480p** and **92.9 s at 720p** from prompt submission to a saved MP4 with stereo audio. We ran each resolution once.

| Ten sequential attempts | Calculation | Estimated render time |
| --- | --- | ---: |
| All at 720p | 10 × 92.9 s | 15 min 29 s |
| Nine drafts and one final render | 9 × 39.1 s + 92.9 s | 7 min 25 s |

The estimated savings depend on the first 720p take working. Changing resolution can change the shot. The [15-second puppy video](03-puppies.mp4) is a separate example.

![FastH3 memory use by resolution and duration](04-fasth3.png)

[Full field notes](article.md) cover product photography, video, music, voiceovers, meeting transcription and document review. The proposed client jobs are examples. The measurements here cover individual runs.
