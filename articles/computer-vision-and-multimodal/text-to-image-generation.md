---
id: kt:text-to-image-generation
type: Application
title: Text-to-image generation
aliases: [text-to-image synthesis, text-conditioned image generation, T2I]
domain: computer-vision-and-multimodal
summary: >-
  The task of synthesizing a new image from a natural-language description (a prompt) with a
  conditional generative model; the field moved from text-conditioned GANs (2016) through
  autoregressive transformers over image tokens (DALL-E, 2021) to text-conditioned diffusion models,
  which dominate practice today.
maturity: established
broader: [kt:generative-model, kt:computer-vision]
related: [kt:diffusion-model, kt:latent-diffusion-model, kt:generative-adversarial-network, kt:clip, kt:vision-language-model]
relations:
  - {predicate: basedOn, object: kt:diffusion-model}
  - {predicate: dependsOn, object: kt:classifier-free-guidance}
  - {predicate: evaluatedOn, object: kt:ms-coco}
  - {predicate: contrastsWith, object: kt:image-captioning}
  - {predicate: causes, object: kt:deepfake}
  - {predicate: implementedIn, object: kt:hugging-face-diffusers}
sources:
  - id: s1
    title: "Generative Adversarial Text to Image Synthesis"
    publisher: Reed, Akata, Yan, Logeswaran, Schiele and Lee, ICML 2016, PMLR 48:1060–1069
    url: https://proceedings.mlr.press/v48/reed16.html
    type: peer-reviewed
    accessed: 2026-12-09
  - id: s2
    title: "Zero-Shot Text-to-Image Generation"
    publisher: Ramesh, Pavlov, Goh, Gray, Voss, Radford, Chen and Sutskever, ICML 2021, PMLR 139:8821–8831
    url: https://proceedings.mlr.press/v139/ramesh21a.html
    type: peer-reviewed
    accessed: 2026-12-09
  - id: s3
    title: "Photorealistic Text-to-Image Diffusion Models with Deep Language Understanding"
    publisher: Saharia et al., Advances in Neural Information Processing Systems 35 (NeurIPS 2022)
    url: https://proceedings.neurips.cc/paper_files/paper/2022/hash/ec795aeadae0b7d230fa35cbaf04c041-Abstract.html
    type: peer-reviewed
    accessed: 2026-12-09
  - id: s4
    title: "Classifier-Free Diffusion Guidance (arXiv:2207.12598)"
    publisher: Ho and Salimans, authors' arXiv version (July 2022); short version at a NeurIPS 2021 workshop
    url: https://arxiv.org/abs/2207.12598
    type: primary
    accessed: 2026-12-09
  - id: s5
    title: "Text-to-image"
    publisher: Hugging Face Diffusers documentation
    url: https://huggingface.co/docs/diffusers/using-diffusers/conditional_image_generation
    type: official-docs
    accessed: 2026-12-09
  - id: s6
    title: "Reducing Risks Posed by Synthetic Content: An Overview of Technical Approaches to Digital Content Transparency (NIST AI 100-4)"
    publisher: National Institute of Standards and Technology, November 2024
    url: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-4.pdf
    type: government
    accessed: 2026-12-09
created: 2026-12-09
---

# Text-to-image generation

Text-to-image generation is the task of producing a new image that depicts what a natural-language prompt describes. Practical systems are conditional generative models: they learn a distribution over images given text and sample from it, so one prompt can yield many different images, and a fixed random seed makes a result reproducible.[^s5] It is the inverse of image captioning, which maps an image to a description rather than a description to an image.

## Origin and evolution

The first widely cited neural approach was the text-conditioned generative adversarial network of Reed and colleagues at ICML 2016. It fed an embedding of a sentence into both the generator and the discriminator, and produced plausible low-resolution images of birds and flowers from detailed descriptions.[^s1] GAN-based systems stayed narrow, typically trained on one object category at a time.

In 2021 OpenAI's DALL-E paper (Ramesh et al., ICML 2021) recast the task as sequence modeling: a transformer models text tokens and discretized image tokens autoregressively as one stream. The authors report that, given enough data and scale, this simple approach was competitive with earlier domain-specific models when evaluated zero-shot, meaning without training on the evaluation dataset.[^s2]

Diffusion models then became the dominant family. Google's Imagen (Saharia et al., NeurIPS 2022) paired a frozen, text-only pretrained language model (T5) with image diffusion models. Its central finding was that enlarging the text encoder improved sample fidelity and image-text alignment much more than enlarging the image diffusion model. Imagen reported a then state-of-the-art FID of 7.27 on COCO without training on COCO, and introduced the DrawBench prompt suite for human side-by-side comparisons; these figures are the authors' own 2022 claims.[^s3]

## How it works

A modern pipeline has three parts: a text encoder that turns the prompt into embeddings, a denoising network that starts from random noise and removes it step by step while attending to those embeddings, and a decoder that converts the final latent into pixels.[^s5] Most systems also rely on **classifier-free guidance**. A conditional and an unconditional diffusion model are trained jointly, and at sampling time their score estimates are combined, pushing the output further toward the prompt; this trades sample diversity for fidelity, without needing a separate image classifier.[^s4]

In the Hugging Face Diffusers library this surfaces as a few user controls. `guidance_scale` sets how strongly the prompt steers generation: low values allow looser interpretations, while very high values follow the prompt closely but can introduce artifacts. A `negative_prompt` steers the model away from unwanted content, and output height and width have model-specific defaults (512×512 for Stable Diffusion v1.5, 1024×1024 for SDXL, per the docs). Add-ons such as ControlNet add a second conditioning image, like a pose skeleton or depth map, on top of the text prompt.[^s5]

## Evaluation, limitations and risks

Automatic metrics such as FID on COCO captions measure image realism against a reference set but capture prompt faithfulness poorly, which is why Imagen paired FID with human ratings of quality and alignment on DrawBench.[^s3]

The same capability that makes these models useful for design and illustration also makes realistic synthetic media cheap. NIST's November 2024 report on synthetic content says generative tools can accelerate existing harms, naming synthetic child sexual abuse material, non-consensual intimate imagery and fraud.[^s6] It surveys mitigations, including provenance tracking via metadata and overt or covert watermarks, automated detection, and filtering of training data and outputs. It cautions that none of these techniques is a complete solution alone, and that provenance labels can create a false sense of trust.[^s6]

## Connections

Text-to-image generation is an application of a **generative model** within **computer vision**. Its main engines have been the **generative adversarial network** (the 2016 starting point)[^s1] and the **diffusion model**, especially the **latent diffusion model**, which the Diffusers pipelines implement in **Hugging Face Diffusers**.[^s5] It **depends on** classifier-free guidance for prompt adherence.[^s4] Pretrained text encoders supply the conditioning signal (Imagen used T5[^s3]; **CLIP** text encoders are another common choice), linking it to **vision-language models**, which mostly work in the opposite direction. It is benchmarked on **MS-COCO** captions,[^s3] **contrasts with** image captioning, and **causes** risks around **deepfakes** that governance work addresses.[^s6]

## Sources
[^s1]: Reed et al., "Generative Adversarial Text to Image Synthesis", ICML 2016. https://proceedings.mlr.press/v48/reed16.html (accessed 2026-12-09)
[^s2]: Ramesh et al., "Zero-Shot Text-to-Image Generation", ICML 2021. https://proceedings.mlr.press/v139/ramesh21a.html (accessed 2026-12-09)
[^s3]: Saharia et al., "Photorealistic Text-to-Image Diffusion Models with Deep Language Understanding", NeurIPS 2022. https://proceedings.neurips.cc/paper_files/paper/2022/hash/ec795aeadae0b7d230fa35cbaf04c041-Abstract.html (accessed 2026-12-09)
[^s4]: Ho and Salimans, "Classifier-Free Diffusion Guidance", arXiv:2207.12598, 2022. https://arxiv.org/abs/2207.12598 (accessed 2026-12-09)
[^s5]: Hugging Face, "Text-to-image", Diffusers documentation. https://huggingface.co/docs/diffusers/using-diffusers/conditional_image_generation (accessed 2026-12-09)
[^s6]: NIST, "Reducing Risks Posed by Synthetic Content" (NIST AI 100-4), November 2024. https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-4.pdf (accessed 2026-12-09)
