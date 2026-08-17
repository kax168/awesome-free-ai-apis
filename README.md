# Awesome Free AI APIs 🤖✨

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/kax168/awesome-free-ai-apis/pulls)
[![Stars](https://img.shields.io/github/stars/kax168/awesome-free-ai-apis?style=social)](https://github.com/kax168/awesome-free-ai-apis)

> A curated, up-to-date list of **genuinely free AI APIs** — no credit card, no trial expiry, no hidden fees. LLMs, image generation, speech, embeddings, and more.

**Last verified: February 2026**

Building AI apps shouldn't cost a fortune. This list helps developers, indie hackers, and students find **production-ready free AI APIs** across every category.

⭐ Star this repo to stay updated — we verify limits monthly.

---

## Contents

- [LLM APIs (Text Generation)](#llm-apis-text-generation)
- [Image Generation](#image-generation)
- [Speech & Audio](#speech--audio)
- [Embeddings & Search](#embeddings--search)
- [Multimodal](#multimodal)
- [Code Generation](#code-generation)
- [How to Choose](#how-to-choose)
- [Contributing](#contributing)

---

## LLM APIs (Text Generation)

### Tier 1: Truly Free — No Credit Card, No Expiry

| Provider | Best Models | Rate Limit | Daily Quota | Card Required |
|----------|------------|------------|-------------|---------------|
| **[Google AI Studio](https://ai.google.dev/)** | Gemini 2.5 Pro, Flash | 5-15 RPM | 100-1000 req/day | ❌ No |
| **[Groq](https://console.groq.com/)** | Llama 3.3 70B, Llama 4 Scout | 30-60 RPM | 1K-14K req/day | ❌ No |
| **[OpenRouter](https://openrouter.ai/)** | DeepSeek R1, Llama 4, Qwen3 | 20 RPM | 50 req/day | ❌ No |
| **[Mistral AI](https://console.mistral.ai/)** | Mistral Large, Codestral | 2 RPM | 1B tokens/month | ❌ No |
| **[Cerebras](https://cloud.cerebras.ai/)** | Llama 3.3 70B, Qwen3 32B | 30 RPM | 1M tokens/day | ❌ No |
| **[Cohere](https://dashboard.cohere.com/)** | Command R+, Embed 4 | 20 RPM | 1K req/month | ❌ No |
| **[GitHub Models](https://github.com/marketplace/models)** | GPT-4o, GPT-4.1, o3 | 10-15 RPM | 50-150 req/day | ❌ No |
| **[NVIDIA NIM](https://build.nvidia.com/)** | DeepSeek R1, Llama 4 | 40 RPM | 1K credits | ❌ No |
| **[HuggingFace](https://huggingface.co/inference-api)** | 300+ open models | Varies | Small monthly credits | ❌ No |
| **[DeepSeek](https://platform.deepseek.com/)** | DeepSeek V3, R1 | No hard limit | 5M tokens free | ❌ No |
| **[SambaNova](https://cloud.sambanova.ai/)** | Llama 3.3 70B, Qwen 2.5 | 10-30 RPM | $5 credits + free tier | ❌ No |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | Llama 3.2, Mistral 7B | N/A | 10K neurons/day | ❌ No |

| **[OpenClaw AI](https://ai.trxenergy.vip)** | deepseek-r1, qwen3.6-27b, codellama-13b, llama3, llama2, openchat-7b, qwen2.5-1.5b | No hard limit | 50,000 sats/day/IP | ❌ No |

### Tier 2: Free Credits (Expire Eventually)

| Provider | Best Models | Free Credits | Expiry | Card Required |
|----------|------------|-------------|--------|---------------|
| **[xAI](https://console.x.ai/)** | Grok 4, Grok 4.1 Fast | $25 signup | ~3 months | ❌ No |
| **[AI21 Labs](https://studio.ai21.com/)** | Jamba Large, Mini | $10 credits | 3 months | ❌ No |
| **[Fireworks AI](https://fireworks.ai/)** | Llama 3.1 405B, DeepSeek R1 | Limited free | Ongoing | ❌ No |
| **[Together AI](https://api.together.xyz/)** | Llama 4, DeepSeek R1 | $5 signup | ~1 month | ⚠️ Yes |

---

## Image Generation

| Provider | Models | Free Quota | Card Required |
|----------|--------|-----------|---------------|
| **[Google AI Studio](https://ai.google.dev/)** | Imagen 3, Gemini native | Included in free tier | ❌ No |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | FLUX.2, Stable Diffusion | 10K neurons/day | ❌ No |
| **[HuggingFace](https://huggingface.co/inference-api)** | FLUX, SDXL, community models | Small monthly credits | ❌ No |
| **[Pollinations.ai](https://pollinations.ai/)** | FLUX, various open models | Unlimited (fair use) | ❌ No |
| **[NVIDIA NIM](https://build.nvidia.com/)** | SDXL, ControlNet | 1K credits | ❌ No |

---

## Speech & Audio

| Provider | Capabilities | Free Quota | Card Required |
|----------|-------------|-----------|---------------|
| **[Google AI Studio](https://ai.google.dev/)** | TTS, STT, audio understanding | Included in free tier | ❌ No |
| **[ElevenLabs](https://elevenlabs.io/)** | TTS (30+ languages) | 10K chars/month | ❌ No |
| **[Deepgram](https://deepgram.com/)** | STT, real-time transcription | $200 credits | ❌ No |
| **[AssemblyAI](https://www.assemblyai.com/)** | STT, speaker diarization | 100 hrs free | ❌ No |
| **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** | Whisper STT | 10K neurons/day | ❌ No |

---

## Embeddings & Search

| Provider | Models | Free Quota | Card Required |
|----------|--------|-----------|---------------|
| **[Cohere](https://dashboard.cohere.com/)** | Embed v4 (multilingual) | 1K req/month | ❌ No |
| **[Google AI Studio](https://ai.google.dev/)** | text-embedding-004 | 1500 RPM | ❌ No |
| **[Mistral AI](https://console.mistral.ai/)** | mistral-embed | 2 RPM | ❌ No |
| **[HuggingFace](https://huggingface.co/inference-api)** | BGE, E5, GTE, 100+ models | Small monthly credits | ❌ No |
| **[Jina AI](https://jina.ai/)** | jina-embeddings-v3 | 1M tokens free | ❌ No |

---

## Multimodal

| Provider | Capabilities | Free Quota | Card Required |
|----------|-------------|-----------|---------------|
| **[Google AI Studio](https://ai.google.dev/)** | Vision, audio, video, PDF | Included in free tier | ❌ No |
| **[GitHub Models](https://github.com/marketplace/models)** | GPT-4o vision, Llama vision | 50-150 req/day | ❌ No |
| **[OpenRouter](https://openrouter.ai/)** | Various vision models (free) | 50 req/day | ❌ No |
| **[Groq](https://console.groq.com/)** | Llama 3.2 Vision 11B/90B | 30 RPM | ❌ No |

---

## Code Generation

| Provider | Models | Free Quota | Card Required |
|----------|--------|-----------|---------------|
| **[Mistral AI](https://console.mistral.ai/)** | Codestral, Codestral Mamba | 2 RPM | ❌ No |
| **[Google AI Studio](https://ai.google.dev/)** | Gemini 2.5 Pro (code) | 5 RPM | ❌ No |
| **[GitHub Models](https://github.com/marketplace/models)** | GPT-4.1, o3 | 10-15 RPM | ❌ No |
| **[Groq](https://console.groq.com/)** | Llama 3.3 70B, Qwen3 | 30 RPM | ❌ No |
| **[DeepSeek](https://platform.deepseek.com/)** | DeepSeek Coder V3 | No hard limit | ❌ No |

---

## How to Choose

**Building a prototype?** → Start with **Google AI Studio** (best models, most generous limits)

**Need speed?** → **Groq** (300+ tokens/sec on custom LPU hardware)

**Want model variety?** → **OpenRouter** (dozens of models, one API key)

**Code-focused?** → **Mistral Codestral** or **DeepSeek Coder**

**On a budget long-term?** → **DeepSeek** (cheapest paid rates when free runs out)

**Edge/serverless?** → **Cloudflare Workers AI** (runs at the edge, no cold starts)

**Enterprise RAG?** → **Cohere** (best embeddings + reranking combo)

---

## Quick Start Examples

### Google AI Studio (Python)

```python
import google.generativeai as genai

genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel("gemini-2.5-flash")
response = model.generate_content("Explain quantum computing")
print(response.text)
```

### Groq (OpenAI-compatible)

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key="YOUR_GROQ_KEY"
)
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

### OpenRouter (cURL)

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-r1:free","messages":[{"role":"user","content":"Hello!"}]}'
```

---

## Tips for Maximizing Free Tiers

1. **Combine providers** — Use Google AI Studio for heavy lifting, Groq for speed-critical paths, OpenRouter for variety
2. **Cache responses** — Same prompt = same answer. Cache aggressively to save quota
3. **Use smaller models first** — Flash/8B models have higher free limits. Only escalate to Pro/70B when needed
4. **Batch requests** — Send multiple items in one prompt instead of separate API calls
5. **Monitor usage** — Most dashboards show remaining quota. Set up alerts before you hit limits

---

## Contributing

Found a free API we missed? Limits changed? [Open a PR](https://github.com/kax168/awesome-free-ai-apis/pulls) or [create an issue](https://github.com/kax168/awesome-free-ai-apis/issues).

Please include:
- Provider name and URL
- Free tier details (limits, card requirement, expiry)
- Date you verified the information

---

## Related Resources

- [Free for Developers](https://github.com/ripienaar/free-for-dev) — Massive list of free SaaS/PaaS/IaaS
- [Public APIs](https://github.com/public-apis/public-apis) — Collective list of free APIs
- [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) — Curated LLM resources

---

## License

MIT © [LaerKai](https://github.com/kax168)

---

**Made with ❤️ by [LaerKai](https://github.com/kax168)** — Follow for more developer resources!
