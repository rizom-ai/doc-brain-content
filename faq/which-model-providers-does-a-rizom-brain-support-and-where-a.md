---
question: >-
  Which model providers does a Rizom brain support, and where are provider
  credentials configured? Is Mistral supported, and what is documented versus
  uncertain?
status: draft
---
## Answer

**Documented providers:** The `model` section of the `brain.yaml` Reference lists Anthropic, OpenAI, Google, and local text-model providers. Provider prefixes include examples such as `anthropic:claude-haiku-4-5-20251001`. The Integrations section lists the cloud credentials `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, and `GOOGLE_GENERATIVE_AI_API_KEY`, and says a key is needed for each provider used by the configured models.

**Mistral:** The reference does not list Mistral as a supported provider and says an unrecognized provider prefix fails config validation. The published docs therefore do not establish that Mistral can be configured as a native provider.

**Where to configure credentials:** For a self-hosted brain, put the relevant provider key in the environment, typically in `.env`, and select the model under `model` in `brain.yaml`. For models managed through Studio, the reference points to **Studio → Brain → Intelligence → Models** and **Manage AI providers** for shared credentials; deployment-provided keys take precedence.

**Uncertainty:** The docs establish the listed providers and configuration paths, but do not establish support for every model or capability within each provider. They also do not rule out future or custom integrations beyond the documented setup.

## Sources

- [brain.yaml Reference](https://docs.rizom.ai/docs/brain-yaml-reference "doc:brain-yaml-reference")
