# My AI Engineering Path
<!-- Managed by the ai-engineering-from-scratch learning skills.
     Repo: https://github.com/rohitg00/ai-engineering-from-scratch -->

## Mission
理解每天在用的 AI（understand the AI I already use daily）.
Build goal: 還不確定（not sure yet）.

## Placement
- Date: 2026-11-04
- Score: 7/10 (Math & Statistics 2/2, Classical ML 2/2, Deep Learning 1/2, NLP & Transformers 0/2, Applied AI 2/2)
- Entry point: Phase 7: Transformers Deep Dive
- Pace: ~2 h/week

## Path
| Phase | Name | Status | Est. hours |
|-------|------|--------|------------|
| 0 | Setup & Tooling | Skip | -- |
| 1 | Math Foundations | Skip | -- |
| 2 | ML Fundamentals | Skip | -- |
| 3 | Deep Learning Core | Done | 15 |
| 4 | Computer Vision | Skip | -- |
| 5 | NLP — Foundations to Advanced | Done | 30 |
| 6 | Speech & Audio | Skip | -- |
| 7 | Transformers Deep Dive | Do | 14 |
| 8 | Generative AI | Do | 14 |
| 9 | Reinforcement Learning | Do | 13 |
| 10 | LLMs from Scratch | Do | 26 |
| 11 | LLM Engineering | Do | 19 |
| 12 | Multimodal AI | Do | 65 |
| 13 | Tools & Protocols | Do | 76 |
| 14 | Agent Engineering | Do | 55 |
| 15 | Autonomous Systems | Do | 20 |
| 16 | Multi-Agent & Swarms | Do | 28 |
| 17 | Infrastructure & Production | Do | 34 |
| 18 | Ethics, Safety & Alignment | Do | 31 |
| 19 | Capstone Projects | Do | 620 |
| | **Total (Review + Do)** | | **1060** |

Note: Phase 5 is marked Review (not Skip) because the NLP & Transformers area scored 0/2.

## Quiz format

Measured 2026-12-26: in Phase 5 quizzes the correct option is the longest one in 225/232 questions (97%), so picking the longest option scores ~97% without understanding. From 5-25 on, every scored quiz question is run as:

1. Open answer first: question only, no options; the learner answers in one sentence.
2. Then options, rewritten by the tutor to similar lengths so length gives nothing away.
3. Score by the open answer; the multiple-choice pick is secondary.

Scores logged before 5-25 likely overstate understanding; the open-ended check/prediction answers in the notes column are the better signal.

## Progress log
| Date | Lesson | Quiz | Note |
|------|--------|------|------|
| 2026-11-05 | 03-deep-learning-core/01-the-perceptron | 3/3 | Mixed up AND gate with softmax; unsure why sigmoid replaces step (gradients) — revisit in backprop |
| 2026-11-05 | 03-deep-learning-core/02-multi-layer-networks | 3/3 | Warm-up: confused 'linearly separable' with linear feature-label relation; counted params by #layers not width; suggested ReLU (lesson 04) |
| 2026-11-05 | 03-deep-learning-core/03-backpropagation | 3/3 | Hand-computed full backward pass correctly; sign slip on update direction (w - lr*negative grad -> w increases); needed topological sort explained before Q3 |
| 2026-11-05 | 03-deep-learning-core/04-activation-functions | 3/3 | Fixed sign slip from last lesson (warm-up); solid on linear collapse and dead ReLU neurons; softmax now placed correctly as output-only |
| 2026-11-07 | 03-deep-learning-core/05-loss-functions | 2/3 | Strong on CE vs MSE gradients and softmax gradient p-y; mistook label smoothing for an LR schedule in quiz |
| 2026-11-07 | 03-deep-learning-core/06-optimizers | 2/3 | Asked what RMSProp is for (per-parameter step scaling); got bias correction; unsure why momentum lr=0.05 stalled (effective lr x10); didn't recall Adam defaults |
| 2026-11-07 | 03-deep-learning-core/07-regularization | 2/3 | Asked what a batch is; needed BatchNorm vs LayerNorm re-explained (row vs column) before Q1; thought model.eval() enables gradients; warm-up missed Adam defaults again |
| 2026-11-07 | 03-deep-learning-core/08-weight-initialization | 2/3 | Thought identical-init neurons would diverge after updates (they stay identical forever — showed demo); got Var(w)=1/fan_in and ReLU halving; picked 'small dataset' for when to use Xavier |
| 2026-11-08 | 03-deep-learning-core/09-learning-rate-schedules | 3/3 | Classified lr 0.1/0.6/1.1 on x^2 correctly; good warmup reasoning; needed 1cycle explained before Q2; warm-up cleared init review item |
| 2026-11-09 | 03-deep-learning-core/10-mini-framework | 3/3 | Said code is less familiar; thought Sequential.parameters() returns 1 (it's a flat list, 65 here) and described ReLU/Dropout behavior instead of 'no params'; training-loop order explained via dependency chain before quiz |
| 2026-11-10 | 03-deep-learning-core/11-intro-to-pytorch | 3/3 | Got batch tensor shapes; said W is (32,256) — weights don't depend on batch, W=(256,784); asked why GPU suits matmul (independent cells -> parallel). torch not installable in cloud env, used lesson-3 values |
| 2026-11-10 | 03-deep-learning-core/12-intro-to-jax | 3/3 | Missed both warm-ups (autograd = autodiff engine; no_grad = no graph tracking, not freezing) -> chose a quick PyTorch review first, then got deployment check right; solid on grad/vmap/jit roles. jax not installable in env |
| 2026-11-10 | 03-deep-learning-core/13-debugging-neural-networks | 2/3 | Good on overfit-one-batch as a control test; thought it fails due to local minimum (it only proves capacity, not absence of bugs); picked 'overfitting' for val flat from step 0 (suspect data pipeline). Used numpy demo since torch unavailable |
| 2026-11-11 | 05-nlp-foundations-to-advanced/01-text-processing | 2/3 | Predicted regex splits of 12.3/q8h and step-1a rule-order swap correctly; lemmatize missed watched (no ed rule) and (ran,NOUN) table miss; spaCy fix = built-in POS tagger; quiz picked spaCy for transformer pipeline |
| 2026-11-11 | 05-nlp-foundations-to-advanced/02-bag-of-words-tfidf | 2/3 | Warm-up: said ponies->ponie (ies rule gives poni). Got df/IDF (the=1), long-doc bias without L2; thought stop_words='english' keeps 'no' (it removes no/not/of/without); asked for full vectorizer-param walkthrough; quiz picked PCA for TF-IDF-weighted embedding |
| 2026-11-14 | 05-nlp-foundations-to-advanced/03-word-embeddings-word2vec | 3/3 | Started from own question 'how are embeddings made' (warm-up skipped); saw febrile/afebrile antonyms land close; explained chased~a via shared context and chase/chased split (no morphology, small corpus -> fastText next). Ran main.py (numpy) |
| 2026-11-17 | 05-nlp-foundations-to-advanced/04-glove-fasttext-subword | 2/3 | Warm-up: asked what CBOW is; picked post-training projection as embedding matrix (it's W). Reasoned ceftobiprole OOV in word2vec vs fastText n-gram overlap with ceft- drugs; asked what OOV is; got tokenizer-must-match (5-01 review item) right; picked 'small corpus' for fastText over GloVe |
| 2026-11-17 | 05-nlp-foundations-to-advanced/05-sentiment-analysis | 3/3 | Good on NB independence (only ranking matters); traced 'terrible waste of time' miss but missed that NOT_ scoping turned train 'time' into NOT_time; asked whether negation words are predefined or learned (list vs bigram vs transformer); asked again for stop_words/ngram/sublinear meanings in sentiment context |
| 2026-11-18 | 05-nlp-foundations-to-advanced/06-named-entity-recognition | 3/3 | Chose sequential order for rest of Phase 5. Saw DRUG/O can't split adjacent drugs (needs B); all 4 clinical word shapes right (MRSA XXXX, q8h xdx); linked suffix_3 to word2vec co-occurrence instead of fastText char n-grams |
| 2026-11-19 | 05-nlp-foundations-to-advanced/07-pos-tagging-parsing | 3/3 | Said POS is judged from neighbors' tags (= HMM transitions); thought MFT baseline uses previous tag (it ignores context; unseen -> global most-common tag NOUN); correctly saw HMM over-trusting single seen AUX->ADJ transition |
| 2026-11-19 | 05-nlp-foundations-to-advanced/08-cnns-rnns-for-text | 3/3 | Warm-up: confused dependency parse with constituency tree. Thought max-pool position invariance is a drawback (it's a benefit for classification; limitation is beyond filter width); got 1.1^100~1e4 but said 'forgets' (it explodes -> NaN, clip). Asked: are CNN/RNN for next-word prediction (architecture vs objective), Transformer overview, CNN and TextCNN uses |
| 2026-11-29 | 05-nlp-foundations-to-advanced/09-sequence-to-sequence | 3/3 | Understood bottleneck (decoder can't see source); computed greedy 0.15 vs beam 0.36 correctly; linked exposure bias to train/inference mismatch |
| 2026-11-29 | 05-nlp-foundations-to-advanced/10-attention-mechanism | 3/3 | Needed a step-by-step re-explanation (decoder re-reads all encoder states every step); said attention for 'MRSA' in 'bacteremia due to MRSA' lands on word 1 (it's word 4) and unsure how reordering works; computed dot scores 0.52/0.24 and weight shift correctly; asked how decoder state is determined (GRU state from prev state + prev token + context, learned) |
| 2026-11-29 | 05-nlp-foundations-to-advanced/11-machine-translation | 3/3 | Warm-up: picked independent Q/K/V projections for classical attention (that's self-attention; classical K=V=encoder states). Proposed pivot translation for zh->th (NLLB is direct via shared encoder space); vague on why paraphrase gets BLEU 0 (geometric mean of n-gram precisions, zero 3/4-gram) |
| 2026-11-29 | 05-nlp-foundations-to-advanced/12-text-summarization | 3/3 | Saw extractive can't link vanco->dapto switch to AKI (TextRank on clinical note picked 2 vancomycin sentences, missed MRSA/Cr/culture-negative); named hallucination as abstractive risk |
| 2026-12-02 | 05-nlp-foundations-to-advanced/13-question-answering | 3/3 | Saw closed-book risk on rare facts (cefiderocol CRRT) and that wrong retrieval (cefepime) makes reader answer wrong drug -> measure retrieval first; explained toy retriever ranking iPod above iPhone via shared 'was released' (no IDF) |
| 2026-12-03 | 05-nlp-foundations-to-advanced/14-information-retrieval-search | 3/3 | Warm-up: picked bigger context window for squad2 (it adds unanswerable questions). Swapped BM25 vs dense: said BM25 for hvKP vs full name (no shared tokens -> dense) and dense for blaKPC-2/blaNDM-1 (exact IDs -> BM25); RRF ordering right but decimals off; asked what SPLADE is |
| 2026-12-18 | 05-nlp-foundations-to-advanced/15-topic-modeling | 3/3 | Warm-up BM25-vs-dense review item now correct. LDA mixture vs BERTopic single cluster right; picked BERTopic for short IC incident notes. Spotted junk topic (the/s/p) fix; unsure why LDA misgrouped -- 'cut' polysemy and AI docs sharing no words in a 9-doc corpus |
| 2026-12-20 | 05-nlp-foundations-to-advanced/16-text-generation-pre-transformer | 3/3 | Warm-up: read HDBSCAN -1 as main topic (it's outliers). Got zero-count -> sentence prob 0; asked what backoff means; unsure what 'bigram memory' meant until step-by-step trace of 'the cat chased the ran' |
| 2026-12-20 | 05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural | 3/3 | Routed stop-meropenem/policy/CRKP-advice to rule/retrieval/agent correctly; keyword destructive-router check caught only 'discontinue' miss, not Chinese '停掉' (false negative) or 'cancellation' (false positive) |
| 2026-12-20 | 05-nlp-foundations-to-advanced/18-multilingual-nlp | 3/3 | Explained zero-shot transfer via shared meaning space; picked Mandarin over English as source for Taiwanese Hokkien; asked for a tokenizer recap; fertility calc 1.2 vs 2.5 tokens/char right (named speed, missed cost until prompted) |
| 2026-12-22 | 05-nlp-foundations-to-advanced/19-subword-tokenization | 3/3 | Picked SentencePiece for zh-en clinical notes and tiktoken for GPT cost estimate; asked for a step-by-step BPE re-explanation (walked -omycin merges); emoji = bytes count right, vague on ZWJ sequence |
| 2026-12-26 | 05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding | 3/3 | Warm-up: described Unigram as greedy merging (that's BPE; Unigram prunes big->small). Spotted answer-before-reasoning premature commitment; asked for each pitfall explained (recursion, huge enum, strict regex/no null, field order, JSON mode w/o schema) |
| 2026-12-26 | 05-nlp-foundations-to-advanced/21-nli-textual-entailment | 3/3 | Labeled all 3 discharge-summary claims as entailment (2 was contradiction: 'whole course vanco' vs switch; 3 neutral = fabricated, the key hallucination case); saw toy NLI misses paraphrase and negation shortcut on 'No evidence of pneumonia'; asked what zero-shot means |
| 2026-12-26 | 05-nlp-foundations-to-advanced/22-embedding-models-deep-dive | 3/3 | Picked sparse for blaKPC-2/blaNDM-1 query (BM25-vs-dense review item correct again); asked for storage math (500k x 1536 x 4B ~3.1 GB; Matryoshka 256 ~512 MB; +int8 ~128 MB) |
| 2026-12-26 | 05-nlp-foundations-to-advanced/23-chunking-strategies-rag | 3/3 | Warm-up: picked mean-pooled cosine for ColBERT (that's dense; ColBERT = MaxSim). Saw split table makes both halves unretrievable; chose parent-document (helps) where contextual retrieval best rescues the numbers-only chunk |
| 2026-12-26 | 05-nlp-foundations-to-advanced/24-coreference-resolution | 3/3 | Resolved 'She' -> ID consultant correctly; thought pure recency rule would also be right (nearest noun is meropenem; only person-constrained recency works) |
| 2026-12-28 | 05-nlp-foundations-to-advanced/25-entity-linking | 2.5/3 (open) | First lesson on open-answer-first format. Warm-up: gave cataphora example for bridging. Listed only the right sense for CRE (missed creatinine 'Cre' etc. as candidates); asked for EL re-explanation; popularity bias answered as 'new terms low probability' (that's NIL/KB staleness) -> 0.5 |
| 2026-12-28 | 05-nlp-foundations-to-advanced/26-relation-extraction-kg | 1/3 (open) | Warm-up: unsure why EL needs mention recall (ceiling). Spotted hallucinated (vanco, causes, nephrotoxicity) triple; caught dropped years but not dropped co-founder. Open answers: named AEVS for open-IE vs queryability (it's canonicalization onto closed ontology) -> 0; temporal qualifiers right; didn't know REBEL -> 0. MC picks all correct after seeing options |
| 2026-12-28 | 05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks | 1/3 (open) | Warm-up: said coref is for synonyms (that's EL; coref resolves pronouns/nominals). Got calibration need, missed self-evaluation bias; explained toy faithfulness fooled by lexical overlap and NLI claim-split fix. Open: 'average hides failures' answered as calibration -> 0; judge pinning 'affects scores' without comparability -> 0.5; DeepEval as domain (it's CI/pytest gate) -> 0.5 |
| 2026-12-28 | 05-nlp-foundations-to-advanced/28-long-context-evaluation | 2.5/3 (open) | Warm-up: faithfulness split target unclear (split the answer, not source); thought G-Eval adds provenance (it adds explicit eval steps). Classed 3-month antibiotic tally as multi-needle + lost-in-middle and saw NIAH insufficient; asked what depth means. Open: NoLiMa right; spec-sheet two numbers answered as 'sweep depth/length' -> 0.5; TTFT right |
| 2026-12-28 | 05-nlp-foundations-to-advanced/29-dialogue-state-tracking | 2.5/3 (open) | Saw wipe-state loses weight/CrCl and full-history regeneration handles corrections; rule extractor on 'No Italian please, Chinese is fine' -> answered 'no escape hatch' (it returns italian: negation blindness, same as 5-02/05/17/21). Open: rules layer 'avoid serious error' too vague -> 0.5; O(n^2) cost + summarize right; confirmation flow right. Phase 5 complete |
| 2026-12-28 | check-understanding phase 5 | 4.5/8 open (MC 7/8) | Full: negation blindness, popularity bias (now separated from NIL), canonicalization (fixed from AEVS mix-up). Half: NLI neutral (missed 'treat as unsupported'), table split (said recursive+overlap; fix is keep table intact/contextual retrieval), judge eval (got self-eval, missed human calibration). Zero: classical attention Q/K/V (picked self-attention again, also in 5-11 warm-up), structured-output pitfalls (field order + nullable) |

## Review queue
- 03-deep-learning-core/06-optimizers — Adam default hyperparameters (lr=1e-3, b1=0.9, b2=0.999, eps=1e-8); momentum's effective lr = lr/(1-beta)
- 03-deep-learning-core/11-intro-to-pytorch — autograd (automatic differentiation engine) vs torch.no_grad() (skip graph tracking at inference) vs model.eval() (dropout/BatchNorm behavior)
- 03-deep-learning-core/13-debugging-neural-networks — val loss flat from the start = suspect data pipeline (train/val mismatch), not classic overfitting; overfit-one-batch is a screen, passing doesn't prove no bug
- 05-nlp-foundations-to-advanced/01-text-processing — transformer pipelines use the model's own paired tokenizer (token IDs must match the embedding vocab), not spaCy/NLTK; lemmatization needs correct POS
- 05-nlp-foundations-to-advanced/02-bag-of-words-tfidf — TF-IDF weighted embedding = weighted average of token embeddings using TF-IDF scores as weights; sklearn stop_words='english' deletes negations (no/not/without)
- 05-nlp-foundations-to-advanced/04-glove-fasttext-subword — pick fastText over GloVe for OOV-heavy text (misspellings, new drug names, morphologically rich languages); word2vec embedding = W (center table), not W'
- 05-nlp-foundations-to-advanced/10-attention-mechanism — classical attention: Q = decoder state, K = V = encoder states (same tensor); separate Q/K/V projections are Transformer self-attention
- 05-nlp-foundations-to-advanced/14-information-retrieval-search — BM25 for exact identifiers (gene names, codes, versions); dense for paraphrase/abbreviation vs full name; hybrid for both (answered correctly in 2026-12-15 warm-up)
- 05-nlp-foundations-to-advanced/19-subword-tokenization — BPE merges small->big by frequency; WordPiece merges by likelihood gain; Unigram starts big and prunes tokens whose removal least hurts likelihood
- 05-nlp-foundations-to-advanced/21-nli-textual-entailment — for hallucination checks, anything not entailed is a problem: contradiction = wrong, neutral = unsupported/fabricated
- 05-nlp-foundations-to-advanced/22-embedding-models-deep-dive — ColBERT multi-vector scores by MaxSim (each query token's best-matching doc token, summed); mean-pooled single vector is dense
- 05-nlp-foundations-to-advanced/25-entity-linking — popularity bias = web-trained priors favor the common sense of an ambiguous mention (MS, Jordan) over the correct domain sense; distinct from NIL/new entities
- 05-nlp-foundations-to-advanced/25-entity-linking — mention (candidate) recall is the ceiling: disambiguation can't pick an entity that never made the candidate list
- 05-nlp-foundations-to-advanced/26-relation-extraction-kg — open IE for recall, then canonicalize relations onto a closed ontology for queryability (AEVS is the anti-hallucination pipeline, a different problem); REBEL = seq2seq that generates triples with Wikidata property ids
- 05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks — mean score hides catastrophic tail (inspect bottom 10%); self-evaluation inflates 10-20% (use another model family as judge); DeepEval = pytest/CI gate, RAGAS = RAG monitoring, G-Eval = custom rubric inside DeepEval
- 05-nlp-foundations-to-advanced/28-long-context-evaluation — report effective retrieval length (NIAH >=90%) and effective reasoning length (multi-hop >=70%), not just the advertised window; G-Eval's gain is explicit evaluation steps
- 05-nlp-foundations-to-advanced/29-dialogue-state-tracking — keyword slot extractors fall for negation ('No Italian' -> italian); recurring Phase 5 theme with 5-02 stopwords, 5-05 NOT_, 5-17 router, 5-21 NLI shortcut
