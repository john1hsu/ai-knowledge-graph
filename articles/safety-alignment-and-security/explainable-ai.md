---
id: kt:explainable-ai
type: Field
title: Explainable AI
aliases: [XAI, explainable artificial intelligence]
domain: safety-alignment-and-security
summary: >-
  The field of methods and principles for making the outputs and processes of AI systems understandable to the people
  who build, use, regulate or are affected by them, through self-explaining models or post-hoc explanations such as
  feature attributions, local surrogates, counterfactuals and saliency maps.
maturity: established
broader: [kt:machine-learning]
related: [kt:interpretability, kt:ai-ethics, kt:fairness-accountability-and-transparency, kt:nist-ai-risk-management-framework]
relations:
  - {predicate: hasPart, object: kt:lime}
  - {predicate: hasPart, object: kt:shap}
  - {predicate: contrastsWith, object: kt:mechanistic-interpretability}
sources:
  - id: s1
    title: "Explainable Artificial Intelligence (XAI)"
    publisher: Defense Advanced Research Projects Agency (DARPA), program page
    url: https://www.darpa.mil/research/programs/explainable-artificial-intelligence
    type: government
    accessed: 2026-12-02
  - id: s2
    title: "Four Principles of Explainable Artificial Intelligence (NISTIR 8312)"
    publisher: National Institute of Standards and Technology, September 2021 (Phillips, Hahn, Fontana et al.); doi:10.6028/NIST.IR.8312
    url: https://nvlpubs.nist.gov/nistpubs/ir/2021/NIST.IR.8312.pdf
    type: government
    accessed: 2026-12-02
  - id: s3
    title: "\"Why Should I Trust You?\": Explaining the Predictions of Any Classifier"
    publisher: arXiv:1602.04938 (Ribeiro, Singh, Guestrin), KDD 2016
    url: https://arxiv.org/abs/1602.04938
    type: primary
    accessed: 2026-12-02
  - id: s4
    title: "A Unified Approach to Interpreting Model Predictions"
    publisher: Advances in Neural Information Processing Systems 30 (NIPS 2017) (Lundberg, Lee)
    url: https://papers.nips.cc/paper/7062-a
    type: peer-reviewed
    accessed: 2026-12-02
  - id: s5
    title: "Stop Explaining Black Box Machine Learning Models for High Stakes Decisions and Use Interpretable Models Instead"
    publisher: arXiv:1811.10154v3 (Rudin), 2019
    url: https://arxiv.org/abs/1811.10154v3
    type: primary
    accessed: 2026-12-02
created: 2026-12-02
---

# Explainable AI

Explainable AI (XAI) is the body of methods and principles aimed at making an AI system's outputs, and the processes behind them, understandable to the people who depend on it. A prominent early effort was a DARPA research programme whose stated goals were to produce more explainable models while keeping prediction accuracy high, and to let human users understand, appropriately trust and effectively manage AI partners.[^s1] In US federal guidance, explainability is listed as one trustworthiness characteristic alongside interpretability, accuracy, privacy and reliability, rather than as a synonym for interpretability.[^s2]

## Origin

DARPA's XAI programme, run out of its Information Processing Techniques Office, funded new or modified machine-learning techniques that yield more explainable models, combined with human-computer interface work that turns a model into an explanation dialogue.[^s1] Its challenge problems covered classifying events in heterogeneous multimedia data and learning decision policies for simulated autonomous missions, and it explicitly studied the psychology of explanation.[^s1] Its planned final deliverable was a toolkit of ML and HCI software modules; the programme is now listed as complete.[^s1] In parallel, academic work produced the post-hoc explanation methods that became the field's standard tools (see below).[^s3][^s4]

## Principles

NIST's report *Four Principles of Explainable Artificial Intelligence* (NISTIR 8312, September 2021) sets out what an explainable system should do.[^s2] Paraphrased, the principles are:

- **Explanation:** the system supplies evidence or reasons for its outputs or processes.[^s2]
- **Meaningful:** those explanations can be understood by their intended consumers.[^s2]
- **Explanation accuracy:** the explanation correctly reflects why the output was produced or how the system works.[^s2]
- **Knowledge limits:** the system operates only under the conditions it was designed for and with sufficient confidence.[^s2]

The report stresses that explanation accuracy and decision accuracy are separate: a correct decision can come with an inaccurate explanation.[^s2] It also notes that different audiences, such as system builders debugging a model, regulators checking compliance, and end users, need different explanations, and it uses human explainers as a baseline, finding that people often give reasons that do not reflect how they actually decided.[^s2]

## How it works

NIST groups explanation methods into two families.[^s2] **Self-interpretable models**, such as decision trees and regression, are understandable by design. **Post-hoc explanations** are computed after a model is trained, either *locally* for a single decision (LIME, SHAP, counterfactuals, saliency maps) or *globally* for the whole model (partial dependence plots, concept-based tests such as TCAV).[^s2]

LIME (Ribeiro, Singh and Guestrin, KDD 2016) explains one prediction of any classifier by treating the model as a black box: it perturbs the input, records the model's outputs, weights the perturbed samples by proximity to the original, and fits a sparse linear model that is faithful locally.[^s3] A companion method, SP-LIME, picks a small, non-redundant set of explained examples so a user can judge the model overall.[^s3] SHAP (Lundberg and Lee, NIPS 2017) assigns each feature an importance value for a particular prediction; the authors showed it unifies six earlier attribution methods in a class of additive feature-importance measures and argued that this class has a unique solution with a set of desirable properties.[^s4]

## Limitations and critiques

The best-known critique comes from Cynthia Rudin, who argues that explaining black-box models after the fact is likely to perpetuate bad practice and can cause serious harm in high-stakes domains such as healthcare and criminal justice.[^s5] Her recommendation is to design models that are interpretable from the start, and she gives criminal-justice, healthcare and computer-vision examples where such models could replace black boxes.[^s5] NIST's review also records the view, from the literature, that accuracy need not be sacrificed for interpretability, and it observes that genuinely two-way, interactive explanation does not yet exist.[^s2] A further open problem follows from the explanation-accuracy principle: a post-hoc surrogate such as a local linear model can be easy to read yet only approximate what the underlying model actually computes.[^s2][^s3]

## In practice

Explanations serve debugging and training-data checks for developers, compliance review for regulators, and recourse for people affected by automated decisions.[^s2] LIME's original experiments covered text and image classifiers and used human-subject studies on tasks such as deciding whether to trust a prediction or choosing between models.[^s3]

## Connections

XAI is a sub-field of **machine learning**, and NIST treats it as related to but distinct from **interpretability**.[^s2] Its standard local methods, **LIME** and **SHAP**, are parts of the field.[^s3][^s4] It contrasts with **mechanistic interpretability**: XAI's standard local methods attribute an individual output to input features while treating the model as a black box, whereas mechanistic work opens the network to explain its internal computation.[^s3][^s4] Explainability is a trustworthiness characteristic in NIST guidance, linking it to the **NIST AI Risk Management Framework**, and transparency is a core concern of **AI ethics** and the **FAccT** research community.[^s2]

## Sources

[^s1]: DARPA, "Explainable Artificial Intelligence (XAI)", program page. https://www.darpa.mil/research/programs/explainable-artificial-intelligence (accessed 2026-12-02)
[^s2]: Phillips et al., "Four Principles of Explainable Artificial Intelligence", NISTIR 8312, NIST, September 2021. https://nvlpubs.nist.gov/nistpubs/ir/2021/NIST.IR.8312.pdf (accessed 2026-12-02)
[^s3]: Ribeiro, Singh and Guestrin, "\"Why Should I Trust You?\": Explaining the Predictions of Any Classifier", KDD 2016, arXiv:1602.04938. https://arxiv.org/abs/1602.04938 (accessed 2026-12-02)
[^s4]: Lundberg and Lee, "A Unified Approach to Interpreting Model Predictions", NIPS 2017. https://papers.nips.cc/paper/7062-a (accessed 2026-12-02)
[^s5]: Rudin, "Stop Explaining Black Box Machine Learning Models for High Stakes Decisions and Use Interpretable Models Instead", arXiv:1811.10154v3, 2019. https://arxiv.org/abs/1811.10154v3 (accessed 2026-12-02)
