---
id: kt:inverted-index
type: Concept
title: Inverted index
aliases: [inverted file, postings file, inverted list index]
domain: retrieval-and-knowledge
summary: >-
  The core data structure of keyword search engines: a dictionary of terms, each pointing to a postings list of
  the documents (and optionally positions) in which that term occurs, so a query can be answered by reading only
  the lists for its terms instead of scanning every document.
maturity: foundational
broader: [kt:information-retrieval]
related: [kt:tf-idf, kt:hybrid-search, kt:semantic-search, kt:vector-database]
relations:
  - {predicate: implementedIn, object: kt:apache-lucene}
  - {predicate: usedIn, object: kt:bm25}
  - {predicate: contrastsWith, object: kt:approximate-nearest-neighbor-search}
sources:
  - id: s1
    title: "A first take at building an inverted index"
    publisher: Introduction to Information Retrieval, ch. 1.2, Cambridge University Press (2008), online edition, Stanford NLP Group
    url: https://nlp.stanford.edu/IR-book/html/htmledition/a-first-take-at-building-an-inverted-index-1.html
    type: textbook
    accessed: 2026-12-04
  - id: s2
    title: "Postings file compression"
    publisher: Introduction to Information Retrieval, ch. 5.3, Cambridge University Press (2008), online edition, Stanford NLP Group
    url: https://nlp.stanford.edu/IR-book/html/htmledition/postings-file-compression-1.html
    type: textbook
    accessed: 2026-12-04
  - id: s3
    title: "Variable byte codes"
    publisher: Introduction to Information Retrieval, ch. 5.3.1, Cambridge University Press (2008), online edition, Stanford NLP Group
    url: https://nlp.stanford.edu/IR-book/html/htmledition/variable-byte-codes-1.html
    type: textbook
    accessed: 2026-12-04
  - id: s4
    title: "Index compression"
    publisher: Introduction to Information Retrieval, ch. 5, Cambridge University Press (2008), online edition, Stanford NLP Group
    url: https://nlp.stanford.edu/IR-book/html/htmledition/index-compression-1.html
    type: textbook
    accessed: 2026-12-04
  - id: s5
    title: "Package org.apache.lucene.codecs.lucene104 (Lucene 10.4 file format)"
    publisher: Apache Lucene Core 10.5.0 API documentation
    url: https://lucene.apache.org/core/10_5_0/core/org/apache/lucene/codecs/lucene104/package-summary.html
    type: official-docs
    accessed: 2026-12-04
  - id: s6
    title: "Efficient query evaluation using a two-level retrieval process"
    publisher: Broder, Carmel, Herscovici, Soffer and Zien, CIKM 2003 (ACM), IBM Research publication page
    url: https://research.ibm.com/publications/efficient-query-evaluation-using-a-two-level-retrieval-process
    type: peer-reviewed
    accessed: 2026-12-04
  - id: s7
    title: "Inverted files for text search engines"
    publisher: Justin Zobel and Alistair Moffat, ACM Computing Surveys 38(2), 1-55 (2006), RMIT University research repository record
    url: https://research-repository.rmit.edu.au/articles/journal_contribution/Inverted_files_for_text_search_engines/27417441
    type: peer-reviewed
    accessed: 2026-12-04
created: 2026-12-04
---

# Inverted index

An **inverted index** (also called an *inverted file*) is the data structure that makes keyword search fast. Instead of storing, for each document, the words it contains, it stores the reverse: for each term in a **dictionary**, a **postings list** of the identifiers of the documents that contain it.[^s1] To answer a query, a search engine looks up the query's terms and reads only their postings lists, never the full text of the collection. The standard textbook *Introduction to Information Retrieval* describes it as essentially unrivalled for ad hoc text search, and calls the dictionary and inverted index the central data structures of information retrieval.[^s1][^s4] Zobel and Moffat's 2006 *ACM Computing Surveys* tutorial organises the field's progress around new ways of storing, building and querying these indexes.[^s7]

## How it works

Construction follows four steps: collect the documents, tokenize them, normalise the tokens into indexing terms through linguistic preprocessing, and build the index from the result.[^s1] Each document receives a **docID**, typically a serial integer assigned in the order documents are first seen. In the simple sort-based method, the indexer emits one (term, docID) pair per occurrence, sorts the pairs by term and then docID, merges duplicates, and splits the result into a dictionary entry per term plus its sorted postings list.[^s1]

Small example: with documents 1 "neural search engines" and 2 "neural networks", the index holds *neural* → [1, 2], *search* → [1], *engines* → [1], *networks* → [2]. The query *neural AND search* intersects [1, 2] with [1] to give [1]. Because postings are kept sorted by docID, such intersections run as a linear merge over the two lists.[^s1]

The dictionary usually also records each term's **document frequency**, the length of its postings list. It is not needed for plain Boolean matching, but it helps order query processing and supplies the statistic behind ranked-retrieval weights such as idf.[^s1] Richer indexes also store within-document term frequencies and word positions for phrase and proximity queries.[^s5]

## Storage and compression

The dictionary is commonly held in memory and the postings on disk.[^s1] In memory, postings can be linked lists (cheap to update, and extensible to skip lists) or variable-length arrays (no pointer overhead and better cache locality); on disk they are stored contiguously without explicit pointers.[^s1]

Postings compress well because sorted docIDs can be stored as **gaps** between consecutive entries: the docIDs 283047, 283154, 283159, 283202 become 283047 followed by 107, 5 and 43, and very common terms have gaps that are mostly 1.[^s2] Since gaps for rare terms remain large, a variable-length code is required.[^s2] **Variable-byte** coding spends whole bytes per gap, using 7 payload bits plus a continuation bit in each byte; the book presents it as a good trade-off between compression ratio and decoding speed, with bit-level codes such as gamma codes compressing harder at more cost.[^s3] On the Reuters-RCV1 collection (about 800,000 documents and 100 million postings), uncompressed 20-bit docIDs need about 250 MB, and the book reports that variable-byte encoding brought the postings down to 116 MB.[^s2][^s3] Compression saves disk, but the book argues its main payoff is that more postings fit in memory caches, and that reading and decoding compressed data is usually faster than reading it uncompressed.[^s4]

## Query evaluation

Ranked search with scoring functions like BM25 can be expensive when common terms have very long lists, so engines use dynamic pruning. Broder and colleagues' CIKM 2003 method iterates over the query terms' postings in parallel, uses a cheap approximate test built on a "Weak AND" (WAND) operator to select candidates, and fully scores only promising documents; on TREC Web Track data they report more than 90% fewer full evaluations with almost no loss in precision or recall.[^s6] Modern engines store per-block score upper bounds ("impacts") next to skip data so whole blocks of postings can be skipped.[^s5]

## In practice

Apache Lucene, the open-source Java search library, states that its term index belongs to the inverted-index family.[^s5] As of the Lucene 10.4 file format (documented with Lucene 10.5.0 in 2026), an index is a set of independent **segments** that are periodically merged; each segment has a term dictionary (`.tim`/`.tip`) and postings split into document and frequency (`.doc`), position (`.pos`) and payload/offset (`.pay`) files.[^s5] Postings are bit-packed in blocks, whose size grew from 128 to 256 documents in 10.4, with skip entries every 256 and every 8,192 postings.[^s5] The same segment also carries separate vector files (`.vec`, `.vex` and related) for dense-vector search alongside the term index.[^s5]

Limitations follow from the design: an inverted index matches terms only as they were normalised at indexing time, so on its own it cannot find synonyms or paraphrases.[^s1] Keeping it current is also a design problem: compact contiguous postings suit collections that change rarely, so Lucene indexes new documents into fresh segments and merges segments later, dropping deleted documents during the merge.[^s1][^s5]

## Connections

The inverted index is the foundational structure of **information retrieval** and is **implemented in Apache Lucene**.[^s1][^s5] Term statistics it stores, document frequency above all, feed **TF-IDF** weighting, and ranked scoring functions such as **BM25** are evaluated by traversing its postings, which is why it is marked as **used in** BM25 retrieval and why pruning methods like WAND operate on postings.[^s1][^s6] It **contrasts with** **approximate nearest neighbor search** indexes, which organise dense embedding vectors by geometric proximity rather than by term, and which **vector databases** and **semantic search** rely on; **hybrid search** runs both kinds of index side by side and fuses their results.[^s5]

## Sources

[^s1]: Manning, Raghavan and Schütze, Introduction to Information Retrieval, §1.2 "A first take at building an inverted index", Cambridge University Press (2008). https://nlp.stanford.edu/IR-book/html/htmledition/a-first-take-at-building-an-inverted-index-1.html (accessed 2026-12-04)
[^s2]: Manning, Raghavan and Schütze, Introduction to Information Retrieval, §5.3 "Postings file compression", Cambridge University Press (2008). https://nlp.stanford.edu/IR-book/html/htmledition/postings-file-compression-1.html (accessed 2026-12-04)
[^s3]: Manning, Raghavan and Schütze, Introduction to Information Retrieval, §5.3.1 "Variable byte codes", Cambridge University Press (2008). https://nlp.stanford.edu/IR-book/html/htmledition/variable-byte-codes-1.html (accessed 2026-12-04)
[^s4]: Manning, Raghavan and Schütze, Introduction to Information Retrieval, ch. 5 "Index compression", Cambridge University Press (2008). https://nlp.stanford.edu/IR-book/html/htmledition/index-compression-1.html (accessed 2026-12-04)
[^s5]: Apache Lucene, "Package org.apache.lucene.codecs.lucene104", Lucene Core 10.5.0 API documentation. https://lucene.apache.org/core/10_5_0/core/org/apache/lucene/codecs/lucene104/package-summary.html (accessed 2026-12-04)
[^s6]: Broder, Carmel, Herscovici, Soffer and Zien, "Efficient query evaluation using a two-level retrieval process", CIKM 2003. https://research.ibm.com/publications/efficient-query-evaluation-using-a-two-level-retrieval-process (accessed 2026-12-04)
[^s7]: Zobel and Moffat, "Inverted files for text search engines", ACM Computing Surveys 38(2), 1-55 (2006). https://research-repository.rmit.edu.au/articles/journal_contribution/Inverted_files_for_text_search_engines/27417441 (accessed 2026-12-04)
