The biggest hurdle, with any LLM, is the war waged against hallucination. At present, the Ollama family of models has been giving me a run-around in terms of fine-tuning how the model ingests an anonymized prompt, and my architecture boxed me in to trust them to not destroy tokens or invent new ones that do not exist in the vault. 

Adjusting this at the semantic layer proved extremely brittle and unreliable. Regardless of temperature settings, token delimiter adjustment, and hardened system prompting, the model would continuously destroy and hallucinate, and at varying levels of intensity.

Even if I spend weeks generating synthetic datasets and fine-tuning Qwen 2.5 or Mistral via LoRA, fine-tuning only shifts probability weights. An LLM sampling from a softmax distribution can still hit a 0.001% edge case and mutate a token, which violates a strict zero-trust contract. 

Similarly, I ruled out **Multi-Agent voting** (multiplying inference calls destroys the low-latency ASGI requirement) and **GraphRAG / Knowledge Graphs** (which solve retrieval memory and entity relationships across documents, not token-generation integrity during decoding). 

To make it mathematically impossible for the model to destroy or hallucinate tokens, I needed to stop attempting to persuade the model at the _semantic layer_ , and restrict it at the _mechanical layer_ (inside the token sampling loop itself). 

##  **Why Tokens Get Destroyed: Byte-Pair Encoding (BPE)** 

The root cause of token mutation is how tokenizers slice strings. If you pass a bracketed token like {{PERSON_1}} or <ID_94>, the BPE tokenizer breaks it into sub-word tokens (e.g., ["{{", "PER", "SON", "_", "1", "}}"]). During autoregressive generation, the model predicts one sub-piece at a time and frequently drops an underscore, merges brackets, or hallucinates a number. My current **Faker strategy** actually solves 95% of this naturally _if_ constrained properly: 

- **Single-Token Alignment:** If you replace "Lacey Cagney" with "Alice", "Alice" maps to a **single token ID** in almost every BPE vocabulary. A model cannot "half-spell" a single token ID. 

- **The Remaining Vulnerability:** While the model won't misspell "Alice", it might decide to invent "Bob" out of thin air, or fail to output "Alice" when summarizing, or use a lowercase "alice" which fails strict case-sensitive dictionary replacement. 

## **Constrained Decoding & Logit Masking** 

Ollama is a great wrapper, but it abstracts away the raw sampling loop. By switching the Docker container from Ollama to **vLLM** (paired with **XGrammar** or **Outlines** ) or raw **llama.cpp server** (using GBNF grammars and custom logit processors), we gain direct access to the **logits.** 

By manipulating logits before the softmax function runs, you get a mathematical guarantee: 

$$\text{If } \text{logit}(t) = -\infty \implies P(t) = e^{-\infty} = 0$$ 

With direct engine access on **Qwen 2.5** (which has exceptional instruction-following and clean token boundaries) or **Mistral**, we can enforce three mechanical guarantees: 

- **Dynamic Vocabulary Registration (Zero Split-Tokens):** Instead of relying on text delimiters, we dynamically register or map placeholders to dedicated single tokens (like unused <|extra_0|> special tokens built into Qwen's vocabulary), or restrict the Faker pool strictly to names verified to be single tokens in Qwen's tokenizer. Because the placeholder is a single integer ID at the engine level, it is physically impossible for the model to mutate its spelling. 

- **Custom Logit Processors (State-Machine Triggering):** In vLLM, we can pass a lightweight Python LogitsProcessor per request. If the model begins generating a token sequence that looks like an entity or placeholder, the processor intercepts the raw logits and sets every token ID _except_ the exact vaulted entities from that request's Redis state to −∞. The model is forced to pick from the exact tokens present in the prompt. 

## **Architectural Comparison** 

|**Strategy**|**Success Rate**|**Latency**<br>**Impact**|**Engineering**<br>**Effort**|**Verdict**|
|---|---|---|---|---|
|**Fine-Tuning**<br>**(LoRA)**|~99.2%<br>(Probabilistic)|None|High (Data<br>prep + GPU<br>training)|Doesn't<br>guarantee<br>100%; breaks<br>when<br>switching base<br>models.|
|**Multi-Agent**<br>**Voting**|~99.8%<br>(Probabilistic)|Very High<br>(2x–3x TTFB)|Medium|Violates<br>my<br>low-latency<br>ASGI<br>requirement.|
|**Faker +**<br>**Single-Token**<br>**Pool**|~99.5%|Zero|Low|**Keep as**<br>**Baseline.**<br>Ensures<br>entities are<br>natural single<br>tokens.|
|**vLLM /**<br>**llama.cpp +**<br>**Logit Masking**|**100%**<br>**(Deterministic**<br>**)**|Microseconds<br>(~0.05ms/toke<br>n)|Medium (Swap<br>Docker engine)|**Adopt.**<br>Mathematically<br>blocks token<br>mutation and<br>hallucination.|


