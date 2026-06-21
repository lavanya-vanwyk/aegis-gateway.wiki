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
<img width="693" height="1442" alt="Zero-Trust Privacy Gateway Sprint Planning" src="https://github.com/user-attachments/assets/9efa1e28-eeb8-4017-9062-892a0723f70d" />
