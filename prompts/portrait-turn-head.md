# Portrait: change the pose (turn the head)

Same prompt, four models, three independent chains each. Every first attempt is published, with no rerolls. Edit step 3 of 3 in the portrait chain.

## Prompt

```text
Turn the same woman’s head about 30 degrees to her left, keeping her body still. Preserve her recognizable face, copper blunt-fringe bob, teal round glasses, silver star earrings, navy jacket, white top, bookstore background, framing and light. No new objects or text.
```

Settings: aspect ratio 3:4 · resolution 1K · quality medium

## Why the prompt is written this way

Give a measurable change ("about 30 degrees to her left") and say what stays still ("keeping her body still"). Pose edits are where identity drift shows first, so compare faces across the row.

## Input

Input image: each model's own result from the previous step in the same chain (step 2). Every chain is independent.

## Results

| | GPT Image 2.6 Flare (medium) | GPT Image 2.6 Sunburst (medium) | Nano Banana 2.1 | Seedream 5 Pro |
|---|:---:|:---:|:---:|:---:|
| Chain 1 | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s3-1.webp" width="180" alt="GPT Image 2.6 Flare Medium chain 1"></a><br><sub>880×1184</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s3-1.webp" width="180" alt="GPT Image 2.6 Sunburst Medium chain 1"></a><br><sub>880×1184</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s3-1.webp" width="180" alt="Nano Banana 2.1 chain 1"></a><br><sub>896×1200</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s3-1.webp" width="180" alt="Seedream 5 Pro chain 1"></a><br><sub>864×1152</sub> |
| Chain 2 | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r2-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r2-s3-1.webp" width="180" alt="GPT Image 2.6 Flare Medium chain 2"></a><br><sub>880×1184</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r2-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r2-s3-1.webp" width="180" alt="GPT Image 2.6 Sunburst Medium chain 2"></a><br><sub>880×1184</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r2-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r2-s3-1.webp" width="180" alt="Nano Banana 2.1 chain 2"></a><br><sub>896×1200</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r2-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r2-s3-1.webp" width="180" alt="Seedream 5 Pro chain 2"></a><br><sub>864×1152</sub> |
| Chain 3 | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r3-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r3-s3-1.webp" width="180" alt="GPT Image 2.6 Flare Medium chain 3"></a><br><sub>880×1184</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r3-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r3-s3-1.webp" width="180" alt="GPT Image 2.6 Sunburst Medium chain 3"></a><br><sub>880×1184</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r3-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r3-s3-1.webp" width="180" alt="Nano Banana 2.1 chain 3"></a><br><sub>896×1200</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r3-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r3-s3-1.webp" width="180" alt="Seedream 5 Pro chain 3"></a><br><sub>864×1152</sub> |

Click any image for the full-resolution file. Dimensions are the exact returned pixels.

## Try it

Run this prompt on [GPT Image 2.6](https://createvision.ai/gpt-image-2-6?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=portrait-turn-head) · [Nano Banana 2.1](https://createvision.ai/nano-banana-2-1?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=portrait-turn-head) · [Seedream 5 Pro](https://createvision.ai/seedream-5-pro?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=portrait-turn-head).

---
Method: Three independent chains per subject and model. Each step uses the previous result. Up to three jobs in flight; observed waits include queue/network/polling and are not isolated model latency. All first requests retained, no quality rerolls. Advertisements include three independent full-brief generations and a separately labeled one-step reference edit (Midjourney Remix uses the first poster variation, preselected by index, not visual quality); every variation is published. 1K is a requested tier, exact returned dimensions are recorded.

Data: [data/prompts.json](../data/prompts.json) · Source: CreateVision AI cross-model workflow tests, 2026-11-06 to 2026-11-07 · Prompt text: [CC BY 4.0](../LICENSE) · Images and data: [Benchmark Data License](https://createvision.ai/benchmark-data-license/v1-0)
