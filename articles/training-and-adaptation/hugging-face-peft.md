---
id: kt:hugging-face-peft
type: Tool
title: Hugging Face PEFT
aliases: [PEFT library, huggingface/peft]
domain: training-and-adaptation
summary: >-
  An open-source Python library from Hugging Face that implements parameter-efficient fine-tuning methods such as
  LoRA and its variants, prompt and prefix tuning, and IA3, so a large pretrained model can be adapted by training
  and saving only a small set of added parameters.
maturity: established
broader: [kt:parameter-efficient-fine-tuning, kt:fine-tuning]
related: [kt:lora, kt:qlora, kt:prompt-tuning, kt:hugging-face-trl, kt:catastrophic-forgetting, kt:diffusion-model]
relations:
  - {predicate: createdBy, object: kt:hugging-face}
  - {predicate: dependsOn, object: kt:hugging-face-transformers}
  - {predicate: dependsOn, object: kt:pytorch}
  - {predicate: basedOn, object: kt:lora}
sources:
  - id: s1
    title: "PEFT documentation: PEFT"
    publisher: Hugging Face
    url: https://huggingface.co/docs/peft/index
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "PEFT documentation: Quicktour (main)"
    publisher: Hugging Face
    url: https://huggingface.co/docs/peft/main/en/quicktour
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "PEFT documentation: Parameter efficient fine-tuning methods (main)"
    publisher: Hugging Face
    url: https://huggingface.co/docs/peft/main/en/methods/overview
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "PEFT: Parameter-Efficient Fine-Tuning of Billion-Scale Models on Low-Resource Hardware"
    publisher: Hugging Face blog, 10 February 2023 (Mangrulkar and Paul)
    url: https://huggingface.co/blog/peft
    type: primary
    accessed: 2026-12-10
  - id: s5
    title: "huggingface/peft: State-of-the-art Parameter-Efficient Fine-Tuning"
    publisher: GitHub (Hugging Face)
    url: https://github.com/huggingface/peft
    type: primary
    accessed: 2026-12-10
  - id: s6
    title: "LoRA: Low-Rank Adaptation of Large Language Models"
    publisher: arXiv:2106.09685 (Hu, Shen, Wallis, Allen-Zhu, Li, Wang, Wang and Chen), 2021
    url: https://arxiv.org/abs/2106.09685
    type: primary
    accessed: 2026-12-10
created: 2026-12-10
---

# Hugging Face PEFT

**PEFT** (Parameter-Efficient Fine-Tuning) is Hugging Face's open-source library for adapting large pretrained models to downstream tasks by training only a small number of extra parameters while the original weights stay frozen. Its documentation says this cuts compute and storage costs while reaching performance comparable to full fine-tuning, which makes training and storing large language models feasible on consumer hardware.[^s1] The library also positions itself as a reference implementation of many published adaptation methods and integrates with the Hugging Face Transformers, Diffusers and Accelerate libraries.[^s1][^s5]

## Origin

Hugging Face introduced PEFT in a blog post on 10 February 2023 by Sourab Mangrulkar and Sayak Paul. The motivation was twofold: full fine-tuning of billion-parameter models no longer fits on consumer GPUs, and storing a full-size copy per task is wasteful. Their example was mt0-xxl, whose 40 GB checkpoint would be duplicated for every dataset, against PEFT checkpoints of a few megabytes.[^s4] The first release supported four methods: LoRA, prefix tuning, prompt tuning and P-tuning, with (IA)3 and bottleneck adapters announced as next.[^s4] The post reported tuning the 3-billion-parameter T0_3B with LoRA on hardware with 11 GB of memory using Accelerate's DeepSpeed integration, and tuning OPT-6.7b with 8-bit LoRA in Google Colab via bitsandbytes.[^s4] The repository's citation entry is dated 2022 and lists authors including Mangrulkar, Sylvain Gugger, Lysandre Debut, Younes Belkada, Paul, Benjamin Bossan and Marian Tietz.[^s5]

The library's flagship method, LoRA, comes from Hu et al. (2021) at Microsoft: it freezes pretrained weights and injects trainable low-rank decomposition matrices into each Transformer layer. For GPT-3 175B the authors reported roughly 10,000 times fewer trainable parameters and about a third of the GPU memory of Adam fine-tuning, with no added inference latency.[^s6]

## How it works

A user wraps a base model with a method config. In the quicktour, a `LoraConfig` with rank `r=8`, `lora_alpha=32` and `target_modules=["q_proj"]` is passed with a Llama-3.2-1B model to `get_peft_model`, which modifies the model in place and returns a `PeftModel`; module names are matched by suffix, so every attention query projection is targeted.[^s2] The example reports about 852 thousand trainable parameters out of 1.24 billion, or roughly 0.07%.[^s2] Training then uses the standard Transformers `Trainer`, Accelerate or a custom loop.[^s2]

Saving with `save_pretrained` writes only the adapter: a small `adapter_config.json` plus an `adapter_model.safetensors` file, which for a LoRA adapter on OPT-350m is about 6.3 MB against roughly 700 MB for the full model.[^s2] At inference, `PeftModel.from_pretrained` or an `AutoPeftModel` class loads a base model and attaches the adapter, and several named adapters can be loaded onto one base model and switched with `set_adapter`.[^s2]

## Methods

As of December 2026 the documentation groups methods into soft-prompt methods (prompt tuning, prefix tuning, P-tuning and others), layer-tuning methods (such as LayerNorm tuning and trainable tokens) and adapter methods, which include LoRA, described as the most common, along with variants such as AdaLoRA, LoHa, LoKr, OFT, BOFT and IA3.[^s3] The method sidebar lists several dozen techniques, including DoRA and VeRA.[^s3] The docs caution that methods differ in support for quantization, layer types and runtime features, and suggest trying prompting before layer tuning or adapters.[^s3]

## In practice

The README states that quantization can be combined with PEFT methods, citing QLoRA examples that fine-tune Llama-2-7b on a 16 GB GPU via the TRL library.[^s5] Its memory table, measured on an 80 GB A100, shows T0_3B needing 47.14 GB of GPU memory for full fine-tuning versus 14.4 GB with PEFT-LoRA, and 9.8 GB with DeepSpeed CPU offloading.[^s5] For Diffusers, a Stable Diffusion LoRA checkpoint is reported at about 8.8 MB.[^s5] The repository is Apache-2.0 licensed and showed about 21.9k GitHub stars in late 2026; the docs listed v0.22.0 as the latest release.[^s5][^s1]

## Limitations

PEFT inherits the trade-offs of its methods: adapters with lower capacity may not match full fine-tuning on every task, and method support for quantized models or specific layer types is uneven, as the docs acknowledge.[^s3] The quicktour notes that `get_peft_model` mutates the base model in place, and that diagnostic output formats may change between versions.[^s2] Claims that PEFT reduces catastrophic forgetting come from the launch post and depend on the method and task.[^s4]

## Connections

PEFT is a toolkit for **parameter-efficient fine-tuning**, a branch of **fine-tuning** (`broader`); the PEFT, **prompt tuning** and **QLoRA** articles point to it via `implementedIn`.[^s1][^s3] It is **based on** **LoRA**, its most-used method,[^s3][^s6] **created by** Hugging Face, and **depends on** **Hugging Face Transformers** and **PyTorch** for models and training.[^s1][^s5] It pairs with **Hugging Face TRL** for preference and RL fine-tuning,[^s5] adapts **diffusion models** through Diffusers,[^s5] and was pitched as a way to limit **catastrophic forgetting**.[^s4]

## Sources
[^s1]: Hugging Face, PEFT documentation, "PEFT". https://huggingface.co/docs/peft/index (accessed 2026-12-10)
[^s2]: Hugging Face, PEFT documentation (main), "Quicktour". https://huggingface.co/docs/peft/main/en/quicktour (accessed 2026-12-10)
[^s3]: Hugging Face, PEFT documentation (main), "Parameter efficient fine-tuning methods". https://huggingface.co/docs/peft/main/en/methods/overview (accessed 2026-12-10)
[^s4]: Mangrulkar and Paul, "PEFT: Parameter-Efficient Fine-Tuning of Billion-Scale Models on Low-Resource Hardware", Hugging Face blog, 10 February 2023. https://huggingface.co/blog/peft (accessed 2026-12-10)
[^s5]: Hugging Face, "huggingface/peft" GitHub repository. https://github.com/huggingface/peft (accessed 2026-12-10)
[^s6]: Hu et al., "LoRA: Low-Rank Adaptation of Large Language Models", arXiv:2106.09685, 2021. https://arxiv.org/abs/2106.09685 (accessed 2026-12-10)
