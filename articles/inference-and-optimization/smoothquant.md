---
id: kt:smoothquant
type: Algorithm
title: SmoothQuant
aliases: [smooth quantization, SmoothQuant W8A8]
domain: inference-and-optimization
summary: >-
  A training-free post-training quantization method for large language models that divides activations and
  multiplies weights by the same per-channel smoothing factors, shifting the difficulty of activation outliers
  into the weights so that both can be stored and multiplied in INT8 (W8A8) with near-FP16 accuracy.
maturity: established
broader: [kt:quantization, kt:post-training-quantization]
related: [kt:awq, kt:gptq, kt:large-language-model, kt:layer-normalization, kt:llm-inference-optimization]
relations:
  - {predicate: introducedIn, object: kt:smoothquant-accurate-and-efficient-post-training-quantization-for-large-language-models}
  - {predicate: influencedBy, object: kt:llm-int8}
  - {predicate: alternativeTo, object: kt:llm-int8}
  - {predicate: implementedIn, object: kt:tensorrt-llm}
  - {predicate: implementedIn, object: kt:fastertransformer}
  - {predicate: enables, object: kt:model-serving}
sources:
  - id: s1
    title: "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models"
    publisher: Xiao, Lin, Seznec, Wu, Demouth and Han (MIT and NVIDIA); authors' arXiv version 2211.10438v7
    url: https://arxiv.org/html/2211.10438v7
    type: primary
    accessed: 2026-11-29
  - id: s2
    title: "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models"
    publisher: Proceedings of the 40th International Conference on Machine Learning (ICML 2023), PMLR 202:38087-38099
    url: https://proceedings.mlr.press/v202/xiao23c.html
    type: peer-reviewed
    accessed: 2026-11-29
  - id: s3
    title: "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale"
    publisher: Dettmers, Lewis, Belkada and Zettlemoyer; NeurIPS 2022, authors' arXiv version 2208.07339
    url: https://arxiv.org/abs/2208.07339
    type: primary
    accessed: 2026-11-29
  - id: s4
    title: "Numerical Precision"
    publisher: NVIDIA TensorRT-LLM documentation (version 1.1.0rc5)
    url: https://nvidia.github.io/TensorRT-LLM/reference/precision.html
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# SmoothQuant

**SmoothQuant** is a post-training quantization (PTQ) technique that lets large language models run with both weights and activations in 8-bit integers (W8A8) without retraining.[^s1] It was developed by Guangxuan Xiao and Ji Lin (MIT), Mickael Seznec, Hao Wu and Julien Demouth (NVIDIA) and Song Han (MIT), posted to arXiv as 2211.10438 and published at ICML 2023 in PMLR volume 202.[^s1][^s2] Its central idea is a mathematically equivalent rescaling that moves quantization difficulty from activations, which are hard to quantize, to weights, which are easy.[^s1]

## The problem: activation outliers

Weight-only methods such as GPTQ and AWQ shrink memory, but activations stay in 16-bit, so the matrix multiplications themselves cannot use INT8 tensor-core kernels.[^s4] Quantizing activations is harder because large transformers develop outliers. Dettmers et al. reported that features with magnitudes up to about 20 times larger than other dimensions appear in a quarter of layers, and that around 6.7B parameters a phase shift spreads them to all layers; these outliers sit in roughly 0.1% of feature dimensions.[^s3] Their LLM.int8() method handled this by keeping the outlier dimensions in a separate 16-bit matrix multiplication while more than 99.9% of values used 8-bit.[^s3]

The SmoothQuant authors made two further observations. Outliers are concentrated in a few fixed channels that persist across tokens, while variation within a channel is small; and with a single per-tensor scale, the ordinary channels are left with only a couple of effective quantization levels.[^s1] Per-channel activation scales would fix accuracy, but they do not map onto standard INT8 GEMM kernels, which scale along the token or output dimension rather than the inner dimension.[^s1]

## How it works

For a linear layer Y = XW, SmoothQuant picks a vector of per-input-channel factors *s* and rewrites the product as Y = (X·diag(s)⁻¹)(diag(s)·W). The output is unchanged, but the activation channels are flattened and the weights absorb the extra range.[^s1] The factors are set from calibration statistics:[^s1]

s_j = max(|X_j|)^α / max(|W_j|)^(1−α)

The **migration strength** α controls how much difficulty moves to the weights. The paper uses α = 0.5 for OPT and BLOOM, reports a sweet spot of about 0.4–0.6 on OPT-175B, and uses larger values for models with harder activations, such as 0.75 for GLM-130B and 0.8–0.9 for Llama-family models, chosen by a small grid search.[^s1] Calibration used 512 random sentences from the Pile, and the factors are computed once and reused for every downstream task.[^s1]

Because the input to most linear layers comes from a LayerNorm or a preceding linear operation, the division by *s* can be folded offline into that layer's parameters, so no extra kernel runs at inference time.[^s1] After smoothing, the inputs and weights of all linear layers and of the attention batched matrix multiplications are quantized to INT8, while lightweight operations such as softmax and LayerNorm stay in FP16.[^s1] The paper defines three efficiency levels, all with per-tensor weights: O1 uses dynamic per-token activation scales, O2 dynamic per-tensor scales, and O3 static per-tensor scales, trading a little accuracy for lower latency.[^s1]

## Results

On OPT-175B, the authors report an average zero-shot accuracy of 66.9% in FP16 against 66.5–66.8% across the SmoothQuant levels, while naive W8A8 and ZeroQuant fell to about 36%.[^s1] LLM.int8() matched FP16 accuracy too, but its mixed-precision path made it almost always slower than FP16 in their PyTorch tests, whereas SmoothQuant was faster in every setting.[^s1] The abstract claims up to 1.56× speedup and 2× memory reduction; the 1.56× figure comes from the FasterTransformer backend, with up to 1.51× in the PyTorch/Hugging Face implementation.[^s1][^s2] The paper also reports serving the 530B-parameter MT-NLG model on a single eight-GPU A100 node instead of sixteen GPUs, with equal average accuracy.[^s1] These are the authors' own benchmarks on 2022–2023 hardware.[^s1]

## Limitations

The static O3 setting lost about 0.8 points on BLOOM-176B and about 1 point on GLM-130B, and GLM-130B needed the top 2% of tokens clipped during calibration.[^s1] The authors also note that α must be tuned per model family and that the method targets W8A8 specifically; going to 4-bit weights and activations was left to future work.[^s1]

## In practice

As of the TensorRT-LLM 1.1 documentation (updated September 2025), NVIDIA lists INT8 SmoothQuant (W8A8) as a supported mode, notes that weights must be preprocessed as the paper describes and ships scripts to do so, and supports per-tensor, per-token and per-channel scaling, with per-token and per-channel usable together.[^s4] Its support matrix marks W8A8 SmoothQuant for families including GPT, GPT-J, LLaMA, Mistral, Qwen, Gemma and BLOOM, alongside FP8, NVFP4 and weight-only GPTQ and AWQ options.[^s4]

## Connections

SmoothQuant is a specific **post-training quantization** algorithm within **quantization**.[^s1] It was **introduced in** the Xiao et al. ICML 2023 paper and is **influenced by** **LLM.int8()**, whose outlier analysis it builds on and to which it is an **alternative** that avoids a mixed-precision path.[^s1][^s3] It relies on **layer normalization** as the place where smoothing factors are folded.[^s1] It is **implemented in** **FasterTransformer** and **TensorRT-LLM**, and **enables** cheaper **model serving** of **large language models**.[^s1][^s4] Compared with **AWQ** and **GPTQ**, which quantize only weights, it quantizes activations as well, making it part of the wider toolkit of **LLM inference optimization**.[^s1][^s4]

## Sources

[^s1]: Xiao, Lin, Seznec, Wu, Demouth and Han, "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models", arXiv 2211.10438v7. https://arxiv.org/html/2211.10438v7 (accessed 2026-11-29)
[^s2]: Xiao et al., "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models", ICML 2023, PMLR 202:38087-38099. https://proceedings.mlr.press/v202/xiao23c.html (accessed 2026-11-29)
[^s3]: Dettmers, Lewis, Belkada and Zettlemoyer, "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale", NeurIPS 2022, arXiv 2208.07339. https://arxiv.org/abs/2208.07339 (accessed 2026-11-29)
[^s4]: NVIDIA, "Numerical Precision", TensorRT-LLM documentation. https://nvidia.github.io/TensorRT-LLM/reference/precision.html (accessed 2026-11-29)
