---
id: kt:mycin
type: Model
title: MYCIN
aliases: [Mycin, MYCIN expert system, MYCIN consultation program]
domain: ai-history
summary: >-
  A rule-based consultation program built at Stanford's Heuristic Programming Project in the early 1970s by Edward
  Shortliffe, Bruce Buchanan, Stanley Cohen and colleagues to advise physicians on antimicrobial therapy for serious
  infections; it combined goal-directed (backward-chaining) inference, certainty factors and an explanation facility,
  and became the archetypal medical expert system.
maturity: historical
broader: [kt:expert-systems, kt:symbolic-ai]
related: [kt:knowledge-base, kt:knowledge-representation, kt:explainable-ai, kt:inference-engine]
relations:
  - {predicate: createdBy, object: kt:edward-shortliffe}
  - {predicate: createdBy, object: kt:bruce-buchanan}
  - {predicate: introducedIn, object: kt:computer-based-medical-consultations-mycin}
  - {predicate: precededBy, object: kt:dendral}
  - {predicate: hasPart, object: kt:certainty-factor-model}
  - {predicate: followedBy, object: kt:emycin}
sources:
  - id: s1
    title: "The Context of the MYCIN Experiments (Chapter 1 of Rule-Based Expert Systems: The MYCIN Experiments of the Stanford Heuristic Programming Project)"
    publisher: B. G. Buchanan and E. H. Shortliffe (eds.), Addison-Wesley, 1984; author-hosted at Columbia University DBMI
    url: https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-01.pdf
    type: primary
    accessed: 2026-12-07
  - id: s2
    title: "A Model of Inexact Reasoning in Medicine"
    publisher: E. H. Shortliffe and B. G. Buchanan, Mathematical Biosciences 23:351–379 (1975), reprinted as Chapter 11 of the MYCIN book
    url: https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-11.pdf
    type: peer-reviewed
    accessed: 2026-12-07
  - id: s3
    title: "An Evaluation of MYCIN's Advice"
    publisher: V. L. Yu, L. M. Fagan, S. W. Bennett, W. J. Clancey et al., JAMA 242:1279–1282 (1979), reprinted as Chapter 31 of the MYCIN book
    url: https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-31.pdf
    type: peer-reviewed
    accessed: 2026-12-07
  - id: s4
    title: "Computer-Based Medical Consultations: MYCIN"
    publisher: E. H. Shortliffe, Elsevier, 1976 (book version of his 1975 Stanford PhD dissertation); Columbia DBMI book page
    url: https://impact.dbmi.columbia.edu/shortliffe/Shortliffe-1976/MYCIN%20thesis%20Book.htm
    type: primary
    accessed: 2026-12-07
  - id: s5
    title: "The Certainty-Factor Model"
    publisher: David Heckerman, Encyclopedia of Artificial Intelligence, 2nd ed., 1992, pp. 131–138 (Microsoft Research publication page)
    url: https://www.microsoft.com/en-us/research/publication/certainty-factor-model/
    type: lab-research
    accessed: 2026-12-07
created: 2026-12-07
---

# MYCIN

**MYCIN** was a computer program developed at Stanford's Heuristic Programming Project to give physicians expert advice on choosing antimicrobial therapy for patients with serious bacterial infections, later extended to meningitis.[^s1][^s5] It is the best-known early expert system and the subject of an unusually thorough published record: Edward Shortliffe's 1975 Stanford dissertation, issued as a book in 1976, and a 1984 volume edited by Bruce Buchanan and Shortliffe collecting a decade of "MYCIN experiments".[^s4][^s1] The name has no deeper meaning; physician Stanton Axline proposed it because "-mycin" is a common suffix of antibiotic names.[^s1]

## Origins

The work began as a collaboration between Stanley Cohen, Stanford's chief of clinical pharmacology, Buchanan, and Shortliffe, whose doctoral dissertation grew out of the work. It grew out of MEDIPHOR, a drug-interaction warning system, and moved from monitoring antibiotic prescriptions toward full therapy consultation.[^s1] The team's first grant application, filed in October 1973, described a collaboration already about a year and a half old, which places the project's start in the early 1970s.[^s1] Its motivation was clinical: studies cited by the authors had found that many antibiotic prescribing decisions in hospitals could not be judged rational.[^s1] MYCIN shared a home and many lessons with `kt:dendral`, the Heuristic Programming Project's earlier chemistry system.[^s1]

## How it worked

MYCIN stored its medical knowledge mostly as conditional production rules, each with a premise (left-hand side) and an action (right-hand side), kept separate from the code that applied them.[^s1] A typical rule said that if an organism is gram-positive, a coccus, and grows in chains, there is suggestive evidence (0.7) that it is a streptococcus.[^s2] Control was mainly **backward chaining**: starting from the goal of recommending therapy, the program worked back through rules whose conclusions it needed, asking the physician for laboratory and clinical findings only when no rule could infer them, which its authors described as evidence gathering.[^s1] The authors broke therapy selection into a four-part decision process, and viral and fungal organisms were added once meningitis joined the domain.[^s1]

Two further components made MYCIN influential. An **explanation subsystem**, listed among the core components in the original grant proposal, let the program account for its questions and conclusions in terms of the rules it used.[^s1] And the **certainty-factor model**, published by Shortliffe and Buchanan in 1975, attached numeric strengths of belief and disbelief to rules and conclusions and combined them as evidence accumulated.[^s2] The authors adopted it instead of Bayes' theorem because much expert knowledge lacked the data for rigorous probabilities and experts did not express their reasoning in coherent probabilistic terms; they presented it as an approximation to conditional probability, not a rejection of Bayesian methods where data exist.[^s2]

## Evaluation

The most cited test, published in JAMA in 1979, gave ten diagnostically difficult meningitis cases to MYCIN, the treating physicians, five Stanford infectious-disease faculty, a fellow, a resident and a medical student.[^s3] Eight outside infectious-disease specialists, blinded to which prescriber was a computer, rated each therapy. Of 80 ratings, 65% judged MYCIN's recommendations acceptable, against 42.5% to 62.5% for the faculty and 30% for the student, and MYCIN never failed to cover a treatable pathogen.[^s3] The authors themselves flagged the small sample, the deliberately varied case mix and the unanswered questions of physician acceptance, patient impact, cost and legal liability.[^s3]

## Legacy and limitations

MYCIN was never put into routine clinical use; it was conceived as a research response to the need for expert therapy advice.[^s1] Its larger impact was on AI methods. Stripping out the medical knowledge produced EMYCIN, a general shell written largely by William van Melle; Randall Davis's TEIRESIAS studied interactive knowledge acquisition; and William Clancey's GUIDON reused MYCIN-style knowledge bases for tutoring.[^s1] The certainty-factor model became the standard way to handle uncertainty in rule-based systems, according to David Heckerman, and Shortliffe's book page notes it was widely adopted and analysed in detail by the uncertainty-in-AI research community.[^s5][^s4]

## Connections

MYCIN is a canonical instance of `kt:expert-systems` and of `kt:symbolic-ai`, created by `kt:edward-shortliffe` and `kt:bruce-buchanan` and first described in `kt:computer-based-medical-consultations-mycin`.[^s1][^s4] It followed `kt:dendral` at the Heuristic Programming Project and was in turn generalized into `kt:emycin`.[^s1] Its rule set is an early explicit `kt:knowledge-base` applied by a separate `kt:inference-engine`, a design that shaped `kt:knowledge-representation`.[^s1] Its `kt:certainty-factor-model` was a core component, and its rule-based explanations are an early precursor of `kt:explainable-ai`.[^s2][^s1]

## Sources

[^s1]: B. G. Buchanan and E. H. Shortliffe (eds.), "The Context of the MYCIN Experiments", Chapter 1 of *Rule-Based Expert Systems: The MYCIN Experiments of the Stanford Heuristic Programming Project*, Addison-Wesley, 1984. https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-01.pdf (accessed 2026-12-07)
[^s2]: E. H. Shortliffe and B. G. Buchanan, "A Model of Inexact Reasoning in Medicine", Mathematical Biosciences 23:351–379 (1975); MYCIN book Chapter 11. https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-11.pdf (accessed 2026-12-07)
[^s3]: V. L. Yu, L. M. Fagan, S. W. Bennett, W. J. Clancey, A. C. Scott, J. F. Hannigan, R. L. Blum, B. G. Buchanan and S. N. Cohen, "An Evaluation of MYCIN's Advice", JAMA 242:1279–1282 (1979); MYCIN book Chapter 31. https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-31.pdf (accessed 2026-12-07)
[^s4]: E. H. Shortliffe, *Computer-Based Medical Consultations: MYCIN*, Elsevier, 1976. https://impact.dbmi.columbia.edu/shortliffe/Shortliffe-1976/MYCIN%20thesis%20Book.htm (accessed 2026-12-07)
[^s5]: D. Heckerman, "The Certainty-Factor Model", Encyclopedia of Artificial Intelligence, 2nd ed., 1992. https://www.microsoft.com/en-us/research/publication/certainty-factor-model/ (accessed 2026-12-07)
