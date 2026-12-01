---
id: kt:self-correction
type: Technique
title: Self-correction
aliases: [LLM self-correction, intrinsic self-correction, automated correction of LLM outputs]
domain: prompting-and-reasoning
summary: >-
  The family of methods in which a large language model refines its own response at inference time,
  using feedback it generates itself (intrinsic self-correction) or feedback from external tools,
  knowledge or trained critics; evidence shows it is reliable mainly when that feedback is trustworthy.
maturity: emerging
broader: [kt:test-time-compute, kt:prompt-engineering]
related: [kt:self-refine-iterative-refinement-with-self-feedback, kt:reflexion, kt:tool-use, kt:reasoning-models, kt:multi-agent-debate, kt:process-reward-model]
relations:
  - {predicate: contrastsWith, object: kt:self-consistency}
  - {predicate: mitigates, object: kt:hallucination}
  - {predicate: evaluatedOn, object: kt:gsm8k}
  - {predicate: evaluatedOn, object: kt:humaneval}
  - {predicate: trainedWith, object: kt:reinforcement-learning}
sources:
  - id: s1
    title: "Large Language Models Cannot Self-Correct Reasoning Yet (ICLR 2024 poster page)"
    publisher: ICLR 2024 (Huang, Chen, Mishra, Zheng, Yu, Song, Zhou)
    url: https://iclr.cc/virtual/2024/poster/18956
    type: peer-reviewed
    accessed: 2026-12-01
  - id: s2
    title: "Large Language Models Cannot Self-Correct Reasoning Yet"
    publisher: arXiv 2310.01798v2 (Huang et al.; UIUC and Google DeepMind)
    url: https://arxiv.org/html/2310.01798v2
    type: primary
    accessed: 2026-12-01
  - id: s3
    title: "When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs"
    publisher: TACL vol. 12, pp. 1417-1440, 2024 (Kamoi, Zhang, Zhang, Han, Zhang; Penn State and UIUC)
    url: https://aclanthology.org/2024.tacl-1.78.pdf
    type: peer-reviewed
    accessed: 2026-12-01
  - id: s4
    title: "Automatically Correcting Large Language Models: Surveying the Landscape of Diverse Automated Correction Strategies"
    publisher: TACL vol. 12, pp. 484-506, 2024 (Pan, Saxon, Xu, Nathani, Wang, Wang; UC Santa Barbara)
    url: https://aclanthology.org/2024.tacl-1.27.pdf
    type: peer-reviewed
    accessed: 2026-12-01
  - id: s5
    title: "Training Language Models to Self-Correct via Reinforcement Learning (ICLR 2025 proceedings)"
    publisher: ICLR 2025, pp. 54523-54549 (Kumar, Zhuang, Agarwal, Su et al.; Google DeepMind)
    url: https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html
    type: peer-reviewed
    accessed: 2026-12-01
  - id: s6
    title: "Training Language Models to Self-Correct via Reinforcement Learning"
    publisher: arXiv 2409.12917v2 (Kumar et al., Google DeepMind)
    url: https://arxiv.org/pdf/2409.12917
    type: primary
    accessed: 2026-12-01
created: 2026-12-01
---

# Self-correction

**Self-correction** describes methods in which a language model revises a response it has already produced, during inference, by generating or receiving feedback and then refining the answer; some variants also call on external tools or knowledge.[^s3] Usage of the term varies. In a strict sense only the model's own judgement is involved, while a broad sense also counts feedback from code interpreters, search engines or other models.[^s3] Techniques that merely sample several answers and pick one, such as self-consistency or generate-then-rank, are excluded because they never rewrite a response.[^s3] Two 2024 surveys in *Transactions of the ACL*, by Pan et al. and by Kamoi et al., map the field and its pitfalls.[^s4][^s3]

## How it works

Pan et al. frame correction as three roles: a language model that writes an output (the "patient"), a critic model that diagnoses it, and a refine model that produces a treated output.[^s4] They classify approaches along five axes: what is corrected (hallucination, unfaithful reasoning, harmful content), where feedback comes from, whether feedback is a scalar or natural language, when correction happens, and which strategy applies it.[^s4] Feedback is either human or automated, and automated feedback is either self-feedback from the same model or external feedback from other models, tools, knowledge sources or metrics.[^s4]

On timing, the survey separates training-time correction such as RLHF and self-training, generation-time correction that steers decoding step by step, and post-hoc correction of a finished answer.[^s4] Post-hoc methods include pure self-refinement loops such as Self-Refine and Reflexion, correction with external feedback such as CRITIC (tools), Self-Debug (program execution) and RARR (retrieved evidence), and multi-agent debate.[^s4] A typical prompting loop has three calls: answer the question, ask the model to review that answer for problems, then ask it to answer again in light of the review.[^s2]

## Evidence and critiques

The most cited negative result is Huang et al.'s ICLR 2024 paper, which tested *intrinsic* self-correction, meaning revision without any external feedback.[^s1][^s2] Across GSM8K, CommonSenseQA and HotpotQA, accuracy fell after self-correction for GPT-3.5, GPT-4, GPT-4-Turbo and Llama-2-70b-chat. For example, GPT-4 on GSM8K went from 95.5 to 89.0 after two rounds, and GPT-3.5 on CommonSenseQA collapsed from 75.8 to 41.8 (figures as reported by the authors in 2023-2024).[^s2] Earlier gains disappeared once the loop could no longer use ground-truth labels to decide when to stop.[^s2] The authors also showed that multi-agent debate on GSM8K did worse than self-consistency with the same number of responses. They argued that some reported improvements came from a feedback prompt that simply stated the task better than a weak initial prompt.[^s2]

Kamoi et al. sharpened this into a methodology. They call a study unrealistic if it uses oracle information, and unfair if it compares against a deliberately weak initial response.[^s3] Their review found no reliable evidence that prompted LLMs can intrinsically correct their best-possible answers on general tasks. The exceptions are tasks where checking is much easier than generating, for example decomposable lists of answers or puzzles with easily verified solutions.[^s3] In their view, self-correction works well when reliable external feedback is available, such as code execution, and fine-tuning can teach it when large training sets exist (often over 100K examples). They identify generating good feedback as the main bottleneck.[^s3]

## Training models to self-correct

A newer line of work trains the skill directly. SCoRe, from Google DeepMind (ICLR 2025), uses multi-turn online reinforcement learning on entirely self-generated data.[^s5] The authors found that supervised fine-tuning on offline correction traces fails in two ways. Through distribution shift, the model learns to fix the base model's mistakes rather than its own. Through behaviour collapse, it learns to write a good first attempt and then barely edit it.[^s6] SCoRe first trains a second-attempt policy while keeping the first attempt close to the base model. It then optimises both attempts with a reward bonus for turning a wrong answer into a right one and a penalty for the reverse.[^s6] The authors reported that this raised self-correction by 15.6 points on MATH for Gemini 1.5 Flash and by 9.1 points on HumanEval for Gemini 1.0 Pro.[^s5] On MATH, the base model's second attempt was 11.2 points worse than its first, while SCoRe's was 4.4 points better.[^s6]

## In practice

The research supports three practical points. Pair revision loops with a trustworthy signal such as tests, a compiler, a retriever or a trained verifier. Give the initial prompt as much task detail as the feedback prompt. Compare any loop with sampling baselines such as self-consistency at matched cost.[^s2][^s3]

## Connections

Self-correction is a way of spending **test-time compute** and a pattern within **prompt engineering**. **Self-Refine** and **Reflexion** are its best-known post-hoc instances.[^s4] It **contrasts with self-consistency**, which aggregates samples instead of revising them, and with **multi-agent debate**, which Huang et al. found behaves more like consistency than correction.[^s2][^s3] Feedback from **tool use** and step-level verifiers such as **process reward models** is what makes it dependable, and **hallucination** is one of the main errors it targets.[^s4] Studies evaluate it on **GSM8K** and **HumanEval**, and SCoRe trains it with **reinforcement learning**, an approach related to how **reasoning models** learn to revise their chains of thought.[^s2][^s5]

## Sources
[^s1]: Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet", ICLR 2024 poster page. https://iclr.cc/virtual/2024/poster/18956 (accessed 2026-12-01)
[^s2]: Huang, Chen, Mishra, Zheng, Yu, Song and Zhou, "Large Language Models Cannot Self-Correct Reasoning Yet", arXiv 2310.01798v2. https://arxiv.org/html/2310.01798v2 (accessed 2026-12-01)
[^s3]: Kamoi, Zhang, Zhang, Han and Zhang, "When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs", TACL 12 (2024). https://aclanthology.org/2024.tacl-1.78.pdf (accessed 2026-12-01)
[^s4]: Pan, Saxon, Xu, Nathani, Wang and Wang, "Automatically Correcting Large Language Models: Surveying the Landscape of Diverse Automated Correction Strategies", TACL 12 (2024). https://aclanthology.org/2024.tacl-1.27.pdf (accessed 2026-12-01)
[^s5]: Kumar et al., "Training Language Models to Self-Correct via Reinforcement Learning", ICLR 2025 proceedings. https://proceedings.iclr.cc/paper_files/paper/2025/hash/871ac99fdc5282d0301934d23945ebaa-Abstract-Conference.html (accessed 2026-12-01)
[^s6]: Kumar et al., "Training Language Models to Self-Correct via Reinforcement Learning", arXiv 2409.12917v2. https://arxiv.org/pdf/2409.12917 (accessed 2026-12-01)
