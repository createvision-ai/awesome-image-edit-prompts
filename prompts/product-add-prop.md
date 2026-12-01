# Product: add one prop without touching the label

Same prompt, four models, three independent chains each. Every first attempt is published, with no rerolls. Edit step 2 of 3 in the product chain.

## Prompt

```text
Add only a small folded cream linen cloth at bottom left behind the bottle. Preserve the exact bottle, ivory body, cobalt cap, brass collar, sage background, camera, scale and typography NOMA / DAILY SERUM / 30 ml. Do not cover the label.
```

Settings: aspect ratio 1:1 · resolution 1K · quality medium

## Why the prompt is written this way

Say where the prop goes ("bottom left behind the bottle") and what it must not do ("Do not cover the label").

## Input

Input image: each model's own result from the previous step in the same chain (step 1). Every chain is independent.

## Results

| | GPT Image 2.6 Flare (medium) | GPT Image 2.6 Sunburst (medium) | Nano Banana 2.1 | Seedream 5 Pro |
|---|:---:|:---:|:---:|:---:|
| Chain 1 | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s2-1.webp" width="180" alt="GPT Image 2.6 Flare Medium chain 1"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s2-1.webp" width="180" alt="GPT Image 2.6 Sunburst Medium chain 1"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s2-1.webp" width="180" alt="Nano Banana 2.1 chain 1"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s2-1.webp" width="180" alt="Seedream 5 Pro chain 1"></a><br><sub>1024×1024</sub> |
| Chain 2 | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r2-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r2-s2-1.webp" width="180" alt="GPT Image 2.6 Flare Medium chain 2"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r2-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r2-s2-1.webp" width="180" alt="GPT Image 2.6 Sunburst Medium chain 2"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r2-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r2-s2-1.webp" width="180" alt="Nano Banana 2.1 chain 2"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r2-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r2-s2-1.webp" width="180" alt="Seedream 5 Pro chain 2"></a><br><sub>1024×1024</sub> |
| Chain 3 | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r3-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r3-s2-1.webp" width="180" alt="GPT Image 2.6 Flare Medium chain 3"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r3-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r3-s2-1.webp" width="180" alt="GPT Image 2.6 Sunburst Medium chain 3"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r3-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r3-s2-1.webp" width="180" alt="Nano Banana 2.1 chain 3"></a><br><sub>1024×1024</sub> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r3-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r3-s2-1.webp" width="180" alt="Seedream 5 Pro chain 3"></a><br><sub>1024×1024</sub> |

Click any image for the full-resolution file. Dimensions are the exact returned pixels.

## Try it

Run this prompt on [GPT Image 2.6](https://createvision.ai/gpt-image-2-6?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=product-add-prop) · [Nano Banana 2.1](https://createvision.ai/nano-banana-2-1?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=product-add-prop) · [Seedream 5 Pro](https://createvision.ai/seedream-5-pro?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=product-add-prop).

---
Method: Three independent chains per subject and model. Each step uses the previous result. Up to three jobs in flight; observed waits include queue/network/polling and are not isolated model latency. All first requests retained, no quality rerolls. Advertisements include three independent full-brief generations and a separately labeled one-step reference edit (Midjourney Remix uses the first poster variation, preselected by index, not visual quality); every variation is published. 1K is a requested tier, exact returned dimensions are recorded.

Data: [data/prompts.json](../data/prompts.json) · Source: CreateVision AI cross-model workflow tests, 2026-11-06 to 2026-11-07 · Prompt text: [CC BY 4.0](../LICENSE) · Images and data: [Benchmark Data License](https://createvision.ai/benchmark-data-license/v1-0)
