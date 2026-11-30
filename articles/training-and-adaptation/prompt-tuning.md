---
id: kt:prompt-tuning
type: Technique
title: Prompt tuning
aliases: [soft prompt tuning, parameter-efficient prompt tuning]
domain: training-and-adaptation
summary: >-
  A parameter-efficient adaptation method that learns a short sequence of continuous "soft prompt" embeddings,
  prepended to the input of a frozen language model, so that only the prompt vectors are trained for each task.
maturity: established
broader: [kt:parameter-efficient-fine-tuning]
related: [kt:prompt-engineering, kt:embeddings, kt:lora, kt:automatic-prompt-optimization, kt:scaling-laws, kt:p-tuning-v2]
relations:
  - {predicate: introducedIn, object: kt:the-power-of-scale-for-parameter-efficient-prompt-tuning}
  - {predicate: createdBy, object: kt:google}
  - {predicate: alternativeTo, object: kt:prefix-tuning}
  - {predicate: contrastsWith, object: kt:fine-tuning}
  - {predicate: evaluatedOn, object: kt:superglue}
  - {predicate: implementedIn, object: kt:hugging-face-peft}
sources:
  - id: s1
    title: "The Power of Scale for Parameter-Efficient Prompt Tuning"
    publisher: arXiv 2104.08691 (EMNLP 2021), Google Research (Lester, Al-Rfou and Constant)
    url: https://ar5iv.labs.arxiv.org/html/2104.08691
    type: primary
    accessed: 2026-11-30
  - id: s2
    title: "P-Tuning: Prompt Tuning Can Be Comparable to Fine-tuning Across Scales and Tasks"
    publisher: ACL 2022, Proceedings of the 60th Annual Meeting of the ACL, Volume 2 Short Papers (Liu et al.)
    url: https://aclanthology.org/2022.acl-short.8
    type: peer-reviewed
    accessed: 2026-11-30
  - id: s3
    title: "Soft prompts"
    publisher: Hugging Face PEFT documentation, conceptual guide (main branch)
    url: https://huggingface.co/docs/peft/main/en/conceptual_guides/prompting
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Prompt tuning"
    publisher: Hugging Face PEFT documentation, package reference
    url: https://huggingface.co/docs/peft/package_reference/prompt_tuning
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# Prompt tuning

**Prompt tuning** adapts a pretrained language model to a task without changing any of its weights. Instead, it learns a small matrix of continuous vectors, a *soft prompt*, that is concatenated in front of the embedded input; gradients flow back through the frozen network but only the prompt vectors are updated.[^s1][^s4] Unlike a hand-written (hard) prompt made of real vocabulary tokens, a soft prompt consists of "virtual tokens" that live in embedding space and are optimized against a dataset, which makes them effective but not human-readable.[^s3]

## Origin

The method was introduced by Brian Lester, Rami Al-Rfou and Noah Constant of Google Research in *The Power of Scale for Parameter-Efficient Prompt Tuning*, posted to arXiv in April 2021 and published at EMNLP 2021.[^s1] The authors present it as a simplification of prefix-tuning, which inserts learned prefixes at every layer, and note that they developed it concurrently with that line of work.[^s1]

## How it works

Given an input of *n* tokens embedded as a matrix *X_e* (size *n × e*) and a learnable prompt *P_e* of *p* vectors (size *p × e*), the model receives the concatenation [*P_e*; *X_e*] and is trained with the usual likelihood objective on the target text; only *P_e* is a free parameter.[^s1] The per-task cost is therefore *p × e* numbers. In the paper's example, a 5-token prompt costs 20,480 parameters, compared with 11 billion for a separate copy of T5-XXL.[^s1] Because every task reuses the same frozen model, serving many tasks means storing many tiny prompts rather than many model copies.[^s1]

The original experiments cast every task as text generation on T5.1.1 checkpoints from Small to XXL and evaluated on the SuperGLUE benchmark.[^s1][^s3] Two practical choices mattered. First, prompt length: 20 or more tokens generally gave a large boost, though the XXL model did well even with a single token.[^s1] Second, initialization: prompts can start from random values, sampled vocabulary embeddings or the embeddings of class-label words; random initialization lagged at small sizes but the gap disappeared at XXL.[^s1] The authors also found that T5's span-corruption pretraining was a poor fit for a frozen, prompt-steered model, and that briefly continuing pretraining with a plain language-modeling objective ("LM adaptation") worked better.[^s1]

## Evidence: the role of scale

The paper's headline result is that prompt tuning becomes competitive as models grow. At 11 billion parameters it matched a strong multi-task model-tuning baseline while using over 20,000 times fewer task-specific parameters.[^s1] It also compared favorably with GPT-3 few-shot prompting reported by Brown et al.: a prompt-tuned T5-Large outperformed the 175-billion-parameter GPT-3 on SuperGLUE despite being over 220 times smaller.[^s1] The authors further reported better robustness than full model tuning under domain shift, training on SQuAD and testing on out-of-domain question-answering sets, and showed that ensembling several prompts on one frozen model is cheap.[^s1]

## Limitations

The strong results depend on size. Liu et al. (ACL 2022) note that prompt tuning had been found to perform poorly on normal-sized models for language-understanding tasks and could not handle hard sequence-labeling tasks, a lack of universality.[^s2] Their P-Tuning v2, an optimized form of deep prompt tuning, reported matching fine-tuning across scales and tasks while tuning 0.1%–3% of parameters, more than input-only prompt tuning uses.[^s2] Learned prompts also resist interpretation, since virtual tokens need not correspond to any word.[^s3]

## In practice

As of November 2026, the Hugging Face PEFT library implements prompt tuning through a `PromptTuningConfig` whose main settings are the number of virtual tokens and the initialization scheme (random, sampled vocabulary, or text supplied by the user).[^s4] Its documentation example tunes a 560-million-parameter BLOOMZ model with 8,192 trainable parameters, about 0.0015% of the total.[^s4] The library groups it with related soft-prompt methods: prefix tuning (vectors in every layer), P-tuning (a prompt encoder, tokens anywhere in the input) and multitask prompt tuning (one shared prompt adapted to target tasks).[^s3]

## Connections

Prompt tuning is a member of **parameter-efficient fine-tuning**, and it **contrasts with** full **fine-tuning**, which updates every weight.[^s1][^s4] It was **introduced in** Lester et al.'s 2021 paper by researchers at **Google** and **evaluated on** **SuperGLUE**.[^s1] It is an **alternative to** **prefix-tuning**, which it simplifies by injecting vectors only at the input layer, and **P-Tuning v2** returns to deep, every-layer prompts to fix its weaknesses on smaller models.[^s1][^s2][^s3] It learns in the space of token **embeddings**, turning the discrete search of **prompt engineering** and **automatic prompt optimization** into continuous gradient descent.[^s3] Its dependence on model size ties it to **scaling laws**, and it is **implemented in** **Hugging Face PEFT** alongside **LoRA**.[^s1][^s3][^s4]

## Sources
[^s1]: Lester, Al-Rfou and Constant, "The Power of Scale for Parameter-Efficient Prompt Tuning", arXiv 2104.08691 (EMNLP 2021). https://ar5iv.labs.arxiv.org/html/2104.08691 (accessed 2026-11-30)
[^s2]: Liu et al., "P-Tuning: Prompt Tuning Can Be Comparable to Fine-tuning Across Scales and Tasks", ACL 2022. https://aclanthology.org/2022.acl-short.8 (accessed 2026-11-30)
[^s3]: Hugging Face, "Soft prompts", PEFT conceptual guide. https://huggingface.co/docs/peft/main/en/conceptual_guides/prompting (accessed 2026-11-30)
[^s4]: Hugging Face, "Prompt tuning", PEFT package reference. https://huggingface.co/docs/peft/package_reference/prompt_tuning (accessed 2026-11-30)
