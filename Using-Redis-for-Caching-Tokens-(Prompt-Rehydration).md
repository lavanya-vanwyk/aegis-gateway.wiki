### Why Redis for this project?

I needed a way to store and map the anonymized words from the user prompt while keeping latency low. Redis provides an easy way to cache and map these tokens in a session, all in-memory. I decided to make the Redis vault password configurable and bound to localhost to ensure the data is not exposed to the internet. The data is also protected by an encryption layer before caching for another layer of security, in the event a user's machine is compromised, Redis dump files will not hold any sensitive plain-text data. 


[Reference: Integrating Redis Caching in FastAPI](https://medium.com/@dronarajgyawali/integrating-redis-caching-in-fastapi-the-right-way-edb212183d45)

