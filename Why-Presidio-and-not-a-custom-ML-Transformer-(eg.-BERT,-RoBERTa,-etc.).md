## Why I thought to (and ultimately decided not to) use a BERT Transformer

As I understood, transformer models are the gold standard for recognizing complex, context-dependent entities like names or organizations.
However, using a raw transformer model like RoBERTa by itself as an inline API gateway presents architectural bottlenecks that make an engine like Microsoft Presidio a preferred choice for production middleware. 

While it would have been interesting exercise to fine-tune a BERT model like RoBERTa for this task, there are two main reasons why I chose Presidio.

1. Latency and Compute Overhead
-    RoBERTa: Running text through a large transformer model for token classification requires significant compute. On standard CPU hardware, this can add anywhere from several hundred milliseconds to multiple seconds per prompt. To get the latency down to an acceptable gateway speed (e.g., <50ms), I would have to host the model on dedicated GPU infrastructure.

-    Presidio: Presidio is lightweight by design. It uses fast regex and rule-based recognizers for structured data, and pipes more complex entity detection (like names) into smaller, highly optimized spaCy models or tiny BERT variants that can run incredibly fast on basic CPU instances.

2. Deterministic vs. Probabilistic Matching

PII falls into two categories: structured patterns (e.g., ID numbers, phone numbers, credit cards) and unstructured strings (e.g., names, addresses).

-    RoBERTa: Transformers look at semantic context. While they are great at guessing if a word is a name based on the surrounding sentence, they are poor at handling strict regular patterns. A BERT model might miss a valid 13-digit South African ID number if it appears in a sentence structure the model hasn't seen before.

-    Presidio: Presidio allows combination of deterministic logic with probabilistic logic. It guarantees that any string matching a specific regular expression (like an ID number) is caught 100% of the time, while simultaneously using a machine learning model to flag soft entities like names.