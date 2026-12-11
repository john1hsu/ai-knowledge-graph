---
id: kt:gated-recurrent-unit
type: Architecture
title: Gated recurrent unit
aliases: [GRU, gated recurrent network, GRU cell]
domain: deep-learning
summary: >-
  A recurrent neural network unit, introduced by Cho et al. in 2014, that uses a reset gate and an update
  gate to decide how much of its previous hidden state to forget or carry forward; a simpler two-gate
  alternative to the LSTM with no separate memory cell.
maturity: established
broader: [kt:recurrent-neural-network, kt:deep-learning]
related: [kt:sequence-to-sequence-learning, kt:machine-translation, kt:automatic-speech-recognition]
relations:
  - {predicate: introducedIn, object: kt:learning-phrase-representations-using-rnn-encoder-decoder}
  - {predicate: createdBy, object: kt:kyunghyun-cho}
  - {predicate: createdBy, object: kt:yoshua-bengio}
  - {predicate: alternativeTo, object: kt:long-short-term-memory}
  - {predicate: mitigates, object: kt:vanishing-gradient-problem}
  - {predicate: implementedIn, object: kt:pytorch}
sources:
  - id: s1
    title: "Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation"
    publisher: EMNLP 2014, pp. 1724–1734 (Cho, van Merriënboer, Gulcehre, Bahdanau, Bougares, Schwenk, Bengio), ACL Anthology
    url: https://aclanthology.org/D14-1179
    type: peer-reviewed
    accessed: 2026-12-11
  - id: s2
    title: "Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation (arXiv:1406.1078, HTML)"
    publisher: Cho et al., authors' arXiv version rendered by ar5iv
    url: https://ar5iv.labs.arxiv.org/html/1406.1078
    type: primary
    accessed: 2026-12-11
  - id: s3
    title: "Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling"
    publisher: arXiv:1412.3555 (Chung, Gulcehre, Cho, Bengio), December 2014
    url: https://arxiv.org/abs/1412.3555
    type: primary
    accessed: 2026-12-11
  - id: s4
    title: "torch.nn.GRU"
    publisher: PyTorch documentation
    url: https://docs.pytorch.org/docs/stable/generated/torch.nn.GRU.md
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Gated recurrent unit

A **gated recurrent unit (GRU)** is a recurrent hidden unit that adds two learned, multiplicative gates to a plain recurrent neural network so that each unit can choose, at every time step, whether to keep its old state, overwrite it, or ignore it when forming a new candidate. It was proposed by Kyunghyun Cho, Yoshua Bengio and colleagues in a paper presented at EMNLP 2014, where it served as the hidden unit inside an RNN encoder–decoder for statistical machine translation.[^s1][^s2] The authors described it as motivated by the LSTM but much simpler to compute and implement, using two gating units instead of the LSTM's larger set.[^s2]

## Origin

The 2014 paper's main contribution was the RNN encoder–decoder: one recurrent network reads a source phrase into a fixed-length vector and a second network generates the target phrase from it, with both trained jointly to maximise the conditional probability of the target given the source.[^s1] Phrase-pair scores from this model were added as an extra feature to a phrase-based translation system and improved its results.[^s1] To make such networks trainable, the authors introduced a new "hidden unit that adaptively remembers and forgets", which later work named the gated recurrent unit.[^s2][^s3]

## How it works

For input $x$ and previous hidden state $h_{t-1}$, the original formulation computes, for each unit $j$ (with $\sigma$ the logistic sigmoid):[^s2]

- reset gate: $r_j = \sigma([W_r x]_j + [U_r h_{t-1}]_j)$
- update gate: $z_j = \sigma([W_z x]_j + [U_z h_{t-1}]_j)$
- candidate state: $\tilde h_j^{t} = \phi([W x]_j + [U(r \odot h_{t-1})]_j)$
- new state: $h_j^{t} = z_j h_j^{t-1} + (1 - z_j)\,\tilde h_j^{t}$[^s2]

When the reset gate is near zero, the candidate effectively ignores the previous state, letting the unit discard information that turns out to be irrelevant.[^s2] The update gate controls how much of the previous state carries over; the authors likened it to the LSTM memory cell because it helps the network retain long-term information.[^s2] Because the new state is a weighted blend of old state and candidate, a unit whose update gate stays near one keeps its state almost unchanged across many steps.[^s2] Since each unit has its own gates, different units learn different time scales: units tracking short-term structure tend to have frequently active reset gates, while units tracking long-term structure have mostly active update gates.[^s2]

Unlike the LSTM, the GRU keeps no separate cell state and has no output gate; the hidden state is both the memory and the output.[^s2]

## Evidence and limitations

The first systematic comparison, by Chung, Gulcehre, Cho and Bengio (December 2014), evaluated tanh, LSTM and GRU units on polyphonic music modelling and speech-signal modelling. It found both gated units clearly better than the traditional tanh unit, and the GRU comparable to the LSTM.[^s3] Because the comparison covered only those tasks, it showed rough parity rather than a general winner, so the choice between the two units remains an empirical one.[^s3]

## In practice

Mainstream frameworks ship the GRU as a built-in layer. PyTorch's `torch.nn.GRU` supports stacked layers (`num_layers`), bidirectional processing, `batch_first` tensor layout and dropout between stacked layers.[^s4] Its documentation notes that its candidate computation differs subtly from the original paper: PyTorch applies the reset gate after the hidden-state matrix product, as $r_t \odot (W_{hn} h_{t-1} + b_{hn})$, rather than before it, a choice made for efficiency.[^s4]

## Connections

The GRU is a kind of **recurrent neural network** within **deep learning**, and an **alternative to** the **long short-term memory** unit: both use gating to **mitigate** the **vanishing gradient problem**, but the GRU merges the memory and hidden state and uses two gates.[^s2][^s3] It was **introduced in** Cho et al.'s RNN encoder–decoder paper, **created by** a team including Kyunghyun Cho and Yoshua Bengio, and first applied to **machine translation**, which made it part of the early history of **sequence-to-sequence learning**.[^s1] Chung et al.'s evaluation on speech signals links it to **automatic speech recognition** research.[^s3] It is **implemented in** **PyTorch**.[^s4]

## Sources
[^s1]: Cho, van Merriënboer, Gulcehre, Bahdanau, Bougares, Schwenk and Bengio, "Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation", EMNLP 2014, pp. 1724–1734 (doi:10.3115/v1/D14-1179). https://aclanthology.org/D14-1179 (accessed 2026-12-11)
[^s2]: Cho et al., arXiv:1406.1078, HTML rendering, section 2.3 "Hidden Unit that Adaptively Remembers and Forgets". https://ar5iv.labs.arxiv.org/html/1406.1078 (accessed 2026-12-11)
[^s3]: Chung, Gulcehre, Cho and Bengio, "Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling", arXiv:1412.3555, 2014. https://arxiv.org/abs/1412.3555 (accessed 2026-12-11)
[^s4]: PyTorch documentation, "torch.nn.GRU". https://docs.pytorch.org/docs/stable/generated/torch.nn.GRU.md (accessed 2026-12-11)
