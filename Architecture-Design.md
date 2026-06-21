The Flow: A user submits a prompt containing sensitive data. The proxy intercepts the request, uses Named Entity Recognition (NER) to detect PII (like South African ID numbers, phone numbers, or addresses), and replaces them with tokens (e.g., [ID_NUM_1]). The sanitized prompt is sent to the LLM. When the LLM responds, the proxy uses a lookup table to re-inject the original PII before delivering the final response to the client.

### Layer 1: The Client Interface (Frontend)

This is the user-facing application where the initial prompt is generated.

-    The Build: A mobile interface built in Flutter. It handles the user session and captures the raw input.

-    The Constraint: The front-end is entirely "dumb" to the masking process. It sends raw data to the gateway and receives the final, readable output, and never communicates directly with the LLM.

### Layer 2: The Privacy Gateway (The Middleware)

The gateway acts as a reverse proxy, intercepting all traffic between the front-end and the external LLM.

-    The Framework: A Python backend using FastAPI provides the speed and async capabilities needed for handling high-volume API requests without creating massive latency bottlenecks.

-    The NLP Masking Engine: Microsoft Presidio to handle Named Entity Recognition (NER) with custom recognizers to catch regional data, such as 13-digit South African ID numbers and local phone formats.

-    The Token Vault: Redis for ephemeral storage of the mapping between the real data and the masked tokens. Fast, temporary key-value storage.

### Layer 3: The LLM Provider

This is the external API (OpenAI, Anthropic, or a locally hosted model). It receives a completely sanitized prompt, generates the logic or response, and returns it to the gateway.


***
### Example of Proxy Flow
<img height="960" alt="Zero-Trust Privacy Gateway Sprint Planning" src="https://github.com/user-attachments/assets/9efa1e28-eeb8-4017-9062-892a0723f70d" />

***
### Why I thought to (and ultimately decided not to) use a BERT Transformer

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