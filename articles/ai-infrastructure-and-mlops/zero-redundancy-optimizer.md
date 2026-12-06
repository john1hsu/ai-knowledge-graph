---
id: kt:zero-redundancy-optimizer
type: Technique
title: Zero Redundancy Optimizer
aliases: [ZeRO, ZeRO-DP, DeepSpeed ZeRO]
domain: ai-infrastructure-and-mlops
summary: >-
  A family of memory optimizations for data-parallel training, introduced by Microsoft researchers in 2019,
  that partitions optimizer states, gradients and finally parameters across devices instead of replicating
  them, so each device stores only a slice of the model state while keeping data-parallel compute and
  communication efficiency.
maturity: established
broader: [kt:distributed-training, kt:data-parallelism]
related: [kt:tensor-parallelism, kt:pipeline-parallelism, kt:activation-checkpointing, kt:adam-optimizer, kt:mixed-precision-training]
relations:
  - {predicate: introducedIn, object: kt:zero-memory-optimizations-toward-training-trillion-parameter-models}
  - {predicate: createdBy, object: kt:microsoft-research}
  - {predicate: implementedIn, object: kt:deepspeed}
  - {predicate: extends, object: kt:data-parallelism}
  - {predicate: alternativeTo, object: kt:model-parallelism}
  - {predicate: enables, object: kt:large-language-model}
sources:
  - id: s1
    title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models"
    publisher: arXiv:1910.02054 (Rajbhandari, Rasley, Ruwase, He; Microsoft)
    url: https://arxiv.org/abs/1910.02054
    type: primary
    accessed: 2026-12-06
  - id: s2
    title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (full text)"
    publisher: ar5iv rendering of arXiv:1910.02054v3
    url: https://ar5iv.labs.arxiv.org/html/1910.02054
    type: primary
    accessed: 2026-12-06
  - id: s3
    title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models"
    publisher: SC20 Proceedings (International Conference for High Performance Computing, Networking, Storage, and Analysis)
    url: https://sc20.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap379.html
    type: peer-reviewed
    accessed: 2026-12-06
  - id: s4
    title: "Zero Redundancy Optimizer (tutorial)"
    publisher: DeepSpeed documentation
    url: https://www.deepspeed.ai/tutorials/zero/
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (publication page)"
    publisher: Microsoft Research
    url: https://www.microsoft.com/en-us/research/publication/zero-memory-optimizations-toward-training-trillion-parameter-models/
    type: lab-research
    accessed: 2026-12-06
created: 2026-12-06
---

# Zero Redundancy Optimizer

The Zero Redundancy Optimizer (ZeRO) is a set of memory optimizations for training very large neural networks across many accelerators. Plain data parallelism gives every device a full copy of the parameters, gradients and optimizer states; ZeRO observes that this replication is redundant and instead partitions those states across the data-parallel group, so each device keeps only its share while still processing its own slice of the batch.[^s2] It was introduced by Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase and Yuxiong He of Microsoft in an arXiv paper first submitted in October 2019 and published at the SC20 supercomputing conference.[^s1][^s3] It is implemented in Microsoft's open-source DeepSpeed library.[^s4][^s5]

## The memory problem it targets

The paper breaks down where memory goes in mixed-precision training with Adam. For a model with Ψ parameters, the fp16 parameters and fp16 gradients each take 2Ψ bytes, while the optimizer states (an fp32 copy of the weights plus Adam's momentum and variance) take KΨ bytes with K = 12, for 16Ψ bytes in total.[^s2] A 1.5-billion-parameter GPT-2 therefore needs at least 24 GB just for model states, although its fp16 weights alone are about 3 GB.[^s2] The authors note that standard data parallelism ran out of memory for models above about 1.4 billion parameters on the 32 GB GPUs of the time.[^s2]

## How it works

ZeRO's data-parallel part (ZeRO-DP) has three cumulative stages:[^s2][^s4]

- **Stage 1 (P_os)** partitions optimizer states; each rank updates only its slice of the weights. The paper reports a 4x memory reduction with the same communication volume as data parallelism.[^s2]
- **Stage 2 (P_os+g)** also partitions the reduced 16-bit gradients, so each rank keeps only the gradients for its optimizer slice, for an 8x reduction at unchanged communication volume.[^s2][^s4]
- **Stage 3 (P_os+g+p)** partitions the 16-bit parameters too, gathering them on demand for each layer's forward and backward pass and releasing them afterwards; memory then falls linearly with the number of data-parallel devices, at a cost of about 50% more communication.[^s2][^s4]

By the paper's arithmetic, a trillion-parameter model whose states need roughly 16 TB could fit at about 16 GB per GPU across 1,024 GPUs with all three stages.[^s2] A second component, ZeRO-R, targets residual memory: it partitions activations across model-parallel ranks (optionally offloading them to CPU), uses constant-size communication buffers, and manages memory by tensor lifetime to avoid fragmentation.[^s2]

## Results and limitations

In the paper, a configuration combining stage 2 with ZeRO-R trained models of over 100 billion parameters on 400 NVIDIA V100 GPUs at about 15 petaflops aggregate, with super-linear speedup as GPUs were added; the authors described this as an 8x increase in trainable model size and a 10x increase in achievable performance over the prior state of the art (as of 2019–2020).[^s1][^s3] They also reported training models of up to 13 billion parameters without any model parallelism, and Microsoft's 17-billion-parameter Turing-NLG language model was trained with ZeRO.[^s1][^s5] These are the authors' own measurements on their cluster. The trade-off is communication: stage 3 adds collective traffic every step, and ZeRO-R activation offloading moves data over slower CPU links, so the best stage depends on interconnect bandwidth and model size.[^s2]

## In practice

DeepSpeed exposes ZeRO through a `zero_optimization` block in its JSON configuration, where a `stage` key selects 1, 2 or 3.[^s4] Its tutorial (updated December 2026) shows a 1.5B GPT-2 that fails with out-of-memory errors on eight V100 GPUs without ZeRO, but trains once stage 1 cuts per-device optimizer memory from 18 GB to 2.25 GB, and a 10B model trained on 32 GPUs with stage 2 plus activation checkpointing.[^s4] Later extensions offload state off the GPU: ZeRO-Offload moves optimizer and gradient state to CPU memory within stage 2, and ZeRO-Infinity, the successor for stage 3, offloads full model state to CPU or NVMe through the `offload_optimizer` and `offload_param` settings.[^s4]

## Connections

ZeRO is a form of distributed training that extends data parallelism, keeping its programming model while removing its redundancy.[^s2] The paper positions it as an alternative to splitting layers with model parallelism such as tensor parallelism, though the two can be combined; its 13B result used neither model nor pipeline parallelism.[^s2] Its memory accounting is specific to mixed-precision training with the Adam optimizer, and it is typically paired with activation checkpointing for residual memory.[^s2][^s4] It was created at Microsoft Research, introduced in the 2019 ZeRO paper, implemented in DeepSpeed, and helped enable the training of large language models such as Turing-NLG.[^s1][^s4][^s5]

## Sources
[^s1]: Rajbhandari, Rasley, Ruwase, He, "ZeRO: Memory Optimizations Toward Training Trillion Parameter Models", arXiv:1910.02054. https://arxiv.org/abs/1910.02054 (accessed 2026-12-06)
[^s2]: Same paper, full text (v3) via ar5iv. https://ar5iv.labs.arxiv.org/html/1910.02054 (accessed 2026-12-06)
[^s3]: SC20 Proceedings entry for the ZeRO paper. https://sc20.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap379.html (accessed 2026-12-06)
[^s4]: DeepSpeed, "Zero Redundancy Optimizer" tutorial. https://www.deepspeed.ai/tutorials/zero/ (accessed 2026-12-06)
[^s5]: Microsoft Research publication page for the ZeRO paper. https://www.microsoft.com/en-us/research/publication/zero-memory-optimizations-toward-training-trillion-parameter-models/ (accessed 2026-12-06)
