---
question: >-
  Can I run a Rizom Brain entirely on my laptop without a cloud API key? What do
  I need for chat and search, and where are the setup instructions?
status: draft
asked: 2
---
## Answer

Yes. Chat and search can run locally without a cloud API key if you configure compatible `local:` models for both conversation and embeddings, and run a local model server such as Ollama. You’ll need to install the models yourself; installing the Brain doesn’t install them. Search uses the embedding model to build its index.

See [Getting Started: Model Keys](https://docs.rizom.ai/docs/getting-started#model-keys) and the [brain.yaml Reference: Model Configuration](https://docs.rizom.ai/docs/brain-yaml-reference#model). The reference cautions that local models may be less reliable for long edits.

## Sources

- [Getting Started](https://docs.rizom.ai/docs/getting-started "doc:getting-started")
- [brain.yaml Reference](https://docs.rizom.ai/docs/brain-yaml-reference "doc:brain-yaml-reference")

## Alternative answers

### Alternative 1

Yes—provided you use local models for both chat and embeddings. The [Getting Started guide](/docs/getting-started) says a local computer is enough to try a Brain; you’ll need Bun 1.5.0 or newer. The default setup expects an OpenAI API key, but no provider key is needed when both `model` and `embeddingModel` in `brain.yaml` use `local:` models.

For chat, run a local text-model runtime such as Ollama and configure a local chat model. For semantic search, configure a local embedding model too, and point `modelRuntime.url` at the local runtime. The [brain.yaml Reference](/docs/brain-yaml-reference) gives example models and setup commands; the [Getting Started guide](/docs/getting-started) covers installation and startup.
