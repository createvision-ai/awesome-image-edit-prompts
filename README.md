# Awesome Image Edit Prompts

![Awesome Image Edit Prompts: the same image-edit prompt run on GPT Image 2.6, Nano Banana 2.1 and Seedream 5 Pro, first attempts side by side](assets/social-preview.png)

Copy-ready prompts for **editing images with AI**: change a background, recolor clothing, turn a head, add a prop, fix poster text. Each prompt is tested on several models with the same input. We published every first attempt.

- **Same prompt, several models, side by side.** GPT Image 2.6 (Flare and Sunburst), Nano Banana 2.1, Seedream 5 Pro, Seedream 5.5 and Midjourney V8.2.
- **Three independent chains per model**, so you can see consistency as well as the best case.
- **Exact returned dimensions** under every image, plus [machine-readable data](data/prompts.json).

Maintained by [CreateVision AI](https://createvision.ai/?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=readme-intro). The prompts are written to transfer: you can use them with any image editor that accepts a reference image.

## Contents

- [Prompt patterns that make edits stick](#prompt-patterns-that-make-edits-stick)
- [Cross-model edits: portrait and product](#cross-model-edits-portrait-and-product)
- [Ad posters: exact text and approved-design edits](#ad-posters-exact-text-and-approved-design-edits)
- [Seedream 5.5 poster workflow](#seedream-55-poster-workflow)
- [Data and license](#data-and-license)
- [Contributing](#contributing)

## Prompt patterns that make edits stick

| Pattern | Example from this list |
|---|---|
| Scope the change: start with "Change only …" | "Change only the background to a softly blurred independent bookstore." |
| List what must survive, item by item | "Preserve the exact same fictional woman, face, copper blunt-fringe bob, teal round glasses …" |
| Carry earlier edits forward in a chain | Step 2 re-lists the bookstore background from step 1 |
| Make the change measurable | "Turn the same woman's head about 30 degrees to her left" |
| Quote every string and close the door | "Exact headline NOMA CITRUS … No other text." |
| Say what the new object must not do | "Do not cover the label." |

## Cross-model edits: portrait and product

Chain 1 of 3 shown. Open a prompt to see all three chains.

| Edit | GPT Image 2.6 Flare (medium) | GPT Image 2.6 Sunburst (medium) | Nano Banana 2.1 | Seedream 5 Pro |
|---|:---:|:---:|:---:|:---:|
| [Portrait: change only the background](prompts/portrait-change-background.md) | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s1-1.webp" width="120" alt="GPT Image 2.6 Flare Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s1-1.webp" width="120" alt="GPT Image 2.6 Sunburst Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s1-1.webp" width="120" alt="Nano Banana 2.1"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s1-1.webp" width="120" alt="Seedream 5 Pro"></a> |
| [Portrait: recolor one garment](prompts/portrait-recolor-clothing.md) | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s2-1.webp" width="120" alt="GPT Image 2.6 Flare Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s2-1.webp" width="120" alt="GPT Image 2.6 Sunburst Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s2-1.webp" width="120" alt="Nano Banana 2.1"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s2-1.webp" width="120" alt="Seedream 5 Pro"></a> |
| [Portrait: change the pose (turn the head)](prompts/portrait-turn-head.md) | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-flare-r1-s3-1.webp" width="120" alt="GPT Image 2.6 Flare Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-sunburst-r1-s3-1.webp" width="120" alt="GPT Image 2.6 Sunburst Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-nano-r1-s3-1.webp" width="120" alt="Nano Banana 2.1"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/portrait-seedream-r1-s3-1.webp" width="120" alt="Seedream 5 Pro"></a> |
| [Product: change only the background](prompts/product-change-background.md) | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s1-1.webp" width="120" alt="GPT Image 2.6 Flare Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s1-1.webp" width="120" alt="GPT Image 2.6 Sunburst Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s1-1.webp" width="120" alt="Nano Banana 2.1"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s1-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s1-1.webp" width="120" alt="Seedream 5 Pro"></a> |
| [Product: add one prop without touching the label](prompts/product-add-prop.md) | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s2-1.webp" width="120" alt="GPT Image 2.6 Flare Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s2-1.webp" width="120" alt="GPT Image 2.6 Sunburst Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s2-1.webp" width="120" alt="Nano Banana 2.1"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s2-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s2-1.webp" width="120" alt="Seedream 5 Pro"></a> |
| [Product: add a small detail, change nothing else](prompts/product-add-detail.md) | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-flare-r1-s3-1.webp" width="120" alt="GPT Image 2.6 Flare Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-sunburst-r1-s3-1.webp" width="120" alt="GPT Image 2.6 Sunburst Medium"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-nano-r1-s3-1.webp" width="120" alt="Nano Banana 2.1"></a> | <a href="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s3-1.webp"><img src="https://cdn.createvision.ai/benchmarks/gpt26-comparisons-20261106/product-seedream-r1-s3-1.webp" width="120" alt="Seedream 5 Pro"></a> |

## Ad posters: exact text and approved-design edits

- [Ad key visual with empty space for copy](prompts/ad-key-visual-copy-space.md)
- [Ad poster with exact headline, price and offer](prompts/ad-poster-exact-text.md)
- [Edit an approved poster: new price, offer and lighting](prompts/ad-poster-edit-price.md)

## Seedream 5.5 poster workflow

A five-step edit chain on one poster, plus transparent-background assets.

- [Poster: recolor the product only](prompts/poster-recolor-product.md)
- [Poster: change the surface finish](prompts/poster-change-material.md)
- [Poster: add one accessory](prompts/poster-add-accessory.md)
- [Poster: change only the backdrop](prompts/poster-change-backdrop.md)
- [Poster: replace the headline text](prompts/poster-replace-headline.md)
- [Transparent-background assets](prompts/transparent-asset.md)

## Data and license

- [`data/prompts.json`](data/prompts.json): every prompt, model, setting, output URL, pixel size and SHA-256 used on these pages.
- Methods: Three independent chains per subject and model. Each step uses the previous result. Up to three jobs in flight; observed waits include queue/network/polling and are not isolated model latency. All first requests retained, no quality rerolls. Advertisements include three independent full-brief generations and a separately labeled one-step reference edit (Midjourney Remix uses the first poster variation, preselected by index, not visual quality); every variation is published. 1K is a requested tier, exact returned dimensions are recorded.
- **Prompts and text** in this repository are licensed under [CC BY 4.0](LICENSE). Reuse, adapt and republish them, including commercially, with attribution: "Prompts by [CreateVision AI](https://github.com/createvision-ai/awesome-image-edit-prompts), CC BY 4.0".
- **Images and data files** (`data/prompts.json` and the linked images) are covered by the [CreateVision AI Benchmark Data License v1.0](https://createvision.ai/benchmark-data-license/v1-0).
- All people and brands in the images are fictional.

## Contributing

New prompts, model results and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## About CreateVision AI

[CreateVision AI](https://createvision.ai/?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=readme-about) is a browser-based AI image and video studio with many models in one place. Generations are private by default.

- [AI Image Editor](https://createvision.ai/ai-image-editor?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=readme-about)
- [Image to Image](https://createvision.ai/image-to-image?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=readme-about)
- [All AI tools](https://createvision.ai/ai-tools?utm_source=github&utm_medium=referral&utm_campaign=awesome-image-edit-prompts&utm_content=readme-about)
