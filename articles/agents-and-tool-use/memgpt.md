---
id: kt:memgpt
type: Architecture
title: MemGPT
aliases: [MemoryGPT, "MemGPT: Towards LLMs as Operating Systems", LLM OS memory architecture, virtual context management]
domain: agents-and-tool-use
summary: >-
  An agent architecture from UC Berkeley (Packer et al., 2023) that gives a language model the illusion of unbounded
  context by treating its prompt like an operating system's main memory and letting the model page information to and
  from external recall and archival stores through its own function calls.
maturity: emerging
broader: [kt:agent-memory, kt:ai-agent]
related: [kt:context-window, kt:retrieval-augmented-generation, kt:generative-agents-interactive-simulacra-of-human-behavior, kt:reflexion]
relations:
  - {predicate: introducedIn, object: kt:memgpt-towards-llms-as-operating-systems}
  - {predicate: createdBy, object: kt:uc-berkeley}
  - {predicate: dependsOn, object: kt:tool-use}
  - {predicate: implementedIn, object: kt:letta}
  - {predicate: evaluatedOn, object: kt:multi-session-chat}
sources:
  - id: s1
    title: "MemGPT: Towards LLMs as Operating Systems"
    publisher: arXiv 2310.08560v2, 12 Feb 2024 (Packer, Wooders, Lin, Fang, Patil, Stoica, Gonzalez; UC Berkeley; authors' version)
    url: https://arxiv.org/pdf/2310.08560
    type: primary
    accessed: 2026-12-05
  - id: s2
    title: "MemGPT: Building Persistent LLM Agents with Long-Term Memory"
    publisher: UC Berkeley Sky Computing Lab project page
    url: https://sky.cs.berkeley.edu/project/memgpt/
    type: academic
    accessed: 2026-12-05
  - id: s3
    title: "MemGPT Is Now Part of Letta"
    publisher: Letta blog, 23 Sep 2024 (Charles Packer and Sarah Wooders)
    url: https://letta.com/blog/memgpt-and-letta
    type: community
    accessed: 2026-12-05
  - id: s4
    title: "Memory Blocks: The Key to Agentic Context Management"
    publisher: Letta blog, 14 May 2025
    url: https://letta.com/blog/memory-blocks
    type: community
    accessed: 2026-12-05
  - id: s5
    title: "Letta, one of UC Berkeley's most anticipated AI startups, has just come out of stealth"
    publisher: TechCrunch, 23 Sep 2024 (Julie Bort)
    url: https://techcrunch.com/2024/09/23/letta-one-of-uc-berkeleys-most-anticipated-ai-startups-has-just-come-out-of-stealth
    type: news
    accessed: 2026-12-05
created: 2026-12-05
---

# MemGPT

**MemGPT** (short for "MemoryGPT") is an architecture for LLM agents that borrows the memory hierarchy of an operating system to work around a model's fixed context window. Rather than enlarging the window, it keeps a small, carefully managed prompt and lets the model itself decide what to page in from, or out to, slower external storage, a technique the authors call *virtual context management*.[^s1][^s2] It was introduced by Charles Packer, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica and Joseph E. Gonzalez of UC Berkeley in a paper first posted to arXiv in October 2023 (version 2 in February 2024).[^s1][^s5]

## Motivation

The paper argues that a model limited to a few thousand tokens can sustain only a few dozen conversational turns or a short document before older material falls out of view, and that simply extending the window is costly because self-attention scales quadratically with sequence length. It also cites evidence that long-context models often fail to use extra context well.[^s1] The analogy is virtual memory: an OS gives programs the impression of large memory by paging between fast RAM and disk, so an LLM could appear to have unbounded context by paging between its prompt and a database.[^s1][^s2]

## Architecture

MemGPT divides memory into two tiers.[^s1]

- **Main context** (the prompt, analogous to RAM) has three contiguous parts: read-only *system instructions* describing the memory tiers and available functions; a fixed-size, read/write *working context* for key facts about the user and the agent's persona, editable only through function calls; and a *FIFO queue* of messages, function calls and results, whose first slot holds a recursive summary of evicted messages.[^s1]
- **External context** (analogous to disk) has *recall storage*, a database into which every message is written, and *archival storage*, a read/write store of arbitrary-length text objects; both must be explicitly searched before their contents reach the model.[^s1]

A *queue manager* enforces the budget. When the prompt passes a warning threshold (the paper's example is 70% of the window), it inserts a system message about "memory pressure" so the model can save important facts first; at the flush threshold (for example 100%) it evicts a block of messages, around half the window in the example, and regenerates the recursive summary. Evicted messages remain retrievable from recall storage.[^s1]

Control flow is event-driven. User messages, system warnings, document uploads and scheduled timers are converted into text events that trigger inference. The model's output is parsed as a function call; results, including errors, are fed back. A call can set a `request_heartbeat` flag to ask for another inference step immediately, which lets the agent chain several operations, such as paging through search results, before yielding to the user.[^s1] Retrieval is paginated so that results never overflow the window.[^s1]

## Evaluation

The authors tested two settings: multi-session chat and analysis of documents larger than the window.[^s1][^s2] For chat they extended the Multi-Session Chat dataset with a sixth session and defined a deep memory retrieval (DMR) task, where the agent must answer a question about earlier sessions. Reported DMR accuracy rose from 38.7% to 66.9% for GPT-3.5 Turbo, 32.1% to 92.5% for GPT-4, and 35.3% to 93.4% for GPT-4 Turbo when wrapped in MemGPT, compared with the same models given a fixed summary.[^s1] In multi-document question answering, MemGPT's accuracy was reported as unaffected by the number of retrieved documents, unlike truncated baselines; on a nested key-value lookup task, plain GPT-4 fell to 0% by three nesting levels while MemGPT with GPT-4 was unaffected. With GPT-3.5, however, MemGPT performed markedly worse, suggesting the design depends on a model that calls functions reliably.[^s1]

## Limitations and open questions

Every memory operation costs an extra model call, so latency and token usage grow with the amount of paging. Results hinge on the underlying model's function-calling skill, as the GPT-3.5 numbers show.[^s1] The thresholds, eviction size and summary policy are hand-set heuristics; the authors list better memory-management policies and additional storage tiers as future work.[^s1]

## Legacy and practice

The paper drew wide attention and its open-source repository grew into a general agent framework. In September 2024 its first two authors launched the company **Letta** from Berkeley's Sky Computing Lab with a $10 million seed round led by Felicis.[^s5] Letta now uses "MemGPT" to mean the original design pattern of an LLM with self-editing memory tools and "Letta" to mean the framework; the Python package moved to `letta`.[^s3] Letta's *memory blocks* (labelled, size-limited sections of the prompt, such as a "human" and a "persona" block, that an agent can edit unless they are marked read-only) descend directly from MemGPT's working context.[^s4]

## Connections

MemGPT is a reference design for **agent memory** and a specific kind of **AI agent**, its broader nodes.[^s1] It exists to stretch the **context window**, and its archival search is a form of **retrieval-augmented generation** in which the model, not a fixed pipeline, issues the queries.[^s1] The whole design **depends on** **tool use**, since every memory move is a function call.[^s1] It was **introduced in** the paper "MemGPT: Towards LLMs as Operating Systems", **created by** UC Berkeley researchers, **evaluated on** Multi-Session Chat, and is **implemented in** the Letta framework.[^s1][^s3] Like **Generative Agents** and **Reflexion**, it keeps experience as natural-language text outside the weights, but it differs by making the model manage its own memory hierarchy.[^s1][^s4]

## Sources
[^s1]: C. Packer, S. Wooders, K. Lin, V. Fang, S. G. Patil, I. Stoica, J. E. Gonzalez, "MemGPT: Towards LLMs as Operating Systems", arXiv 2310.08560v2, 2024. https://arxiv.org/pdf/2310.08560 (accessed 2026-12-05)
[^s2]: UC Berkeley Sky Computing Lab, "MemGPT: Building Persistent LLM Agents with Long-Term Memory", project page. https://sky.cs.berkeley.edu/project/memgpt/ (accessed 2026-12-05)
[^s3]: C. Packer and S. Wooders, "MemGPT Is Now Part of Letta", Letta blog, 23 Sep 2024. https://letta.com/blog/memgpt-and-letta (accessed 2026-12-05)
[^s4]: Letta, "Memory Blocks: The Key to Agentic Context Management", Letta blog, 14 May 2025. https://letta.com/blog/memory-blocks (accessed 2026-12-05)
[^s5]: J. Bort, "Letta, one of UC Berkeley's most anticipated AI startups, has just come out of stealth", TechCrunch, 23 Sep 2024. https://techcrunch.com/2024/09/23/letta-one-of-uc-berkeleys-most-anticipated-ai-startups-has-just-come-out-of-stealth (accessed 2026-12-05)
