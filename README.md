# 免费 AI API 额度与免费 LLM token,逐条核对官方页面

下表每条都在厂商自己的页面上读过原文。"官方页面未写明"指读到的页面没有说;我们不猜。

额度会变,本表每周复核;变动见 Telegram 频道。入口只通往公开频道,频道里再谈转化。

我们每周复核,变动发在 Telegram 频道:[Free LLM API](https://t.me/+NIpC1LxUO6xjMTQ1)

## Free tiers

### Google AI Studio(Gemini API)

- **What you get:** 部分 Gemini 模型有免费的输入与输出 token;当前清单见定价页
- **Limits:** Per-model limits are shown inside AI Studio and are not guaranteed
- **Card:** 官方页面未写明;部分项目需要验证
- **Phone:** 官方页面未写明
- **Watch out:** On the free tier your content is used to improve Google's products
- **Official:** [https://aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- **Checked:** 2026-12-13

### Groq

- **What you get:** 免费档 API 访问开放模型
- **Limits:** Example, openai/gpt-oss-120b: 30 requests/min, 1K requests/day, 8K tokens/min, 200K tokens/day
- **Card:** 升级付费 Developer 档需要;读到的页面在免费档不要求
- **Phone:** 官方页面未写明
- **Official:** [https://console.groq.com/docs/rate-limits](https://console.groq.com/docs/rate-limits)
- **Checked:** 2026-12-13

### Cloudflare Workers AI

- **What you get:** 每天 10,000 Neurons 免费额度
- **Limits:** Resets daily at 00:00 UTC; past the limit further operations fail with an error
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Watch out:** Some models require a paid billing method
- **Official:** [https://developers.cloudflare.com/workers-ai/platform/pricing/](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- **Checked:** 2026-12-13

### OpenRouter(:free 模型)

- **What you get:** 模型 ID 以 :free 结尾的模型
- **Limits:** With less than 10 credits purchased: 20 requests/min and 50 requests/day; with at least 10: 1000 requests/day
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Watch out:** A negative credit balance can block free models too
- **Official:** [https://openrouter.ai/docs/api\_reference/limits](https://openrouter.ai/docs/api_reference/limits)
- **Checked:** 2026-12-13

### Z.ai

- **What you get:** GLM-4.7-Flash、GLM-4.5-Flash 与 GLM-4.6V-Flash 标价为 Free
- **Limits:** Not stated on the official pages we read
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Official:** [https://docs.z.ai/guides/overview/pricing](https://docs.z.ai/guides/overview/pricing)
- **Checked:** 2026-12-13

### Cohere(试用 key)

- **What you get:** 注册账号时自动创建的免费试用 API key
- **Limits:** 1,000 API calls a month; chat 20 requests/min
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Watch out:** Trial keys are not permitted for production or commercial use
- **Official:** [https://docs.cohere.com/docs/rate-limits](https://docs.cohere.com/docs/rate-limits)
- **Checked:** 2026-12-13

### NVIDIA NIM

- **What you get:** NVIDIA Developer Program 成员可用的免费 NIM API 端点
- **Limits:** Not stated on the official pages we read
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Watch out:** For prototyping
- **Official:** [https://docs.api.nvidia.com/nim/docs/product](https://docs.api.nvidia.com/nim/docs/product)
- **Checked:** 2026-12-13

### Kilo Gateway(:free 模型)

- **What you get:** 部分模型免费,无需账号即可用
- **Limits:** Anonymous: 200 requests per hour per IP
- **Card:** 匿名使用免费模型不需要(无需账号)
- **Phone:** 匿名使用免费模型不需要(无需账号)
- **Watch out:** The free list changes; NVIDIA free endpoints are trial only, so send nothing personal or confidential
- **Official:** [https://kilo.ai/docs/gateway/models-and-providers](https://kilo.ai/docs/gateway/models-and-providers)
- **Checked:** 2026-12-13

### Ollama(本地硬件)

- **What you get:** 在自己的硬件上本地运行开放模型
- **Limits:** No usage cap; speed depends on your machine
- **Card:** 不需要:在你的硬件上运行
- **Phone:** 不需要:在你的硬件上运行
- **Official:** [https://ollama.com/pricing](https://ollama.com/pricing)
- **Checked:** 2026-12-13

### SambaNova Cloud

- **What you get:** 未绑支付方式的账号有免费档
- **Limits:** Example, gpt-oss-120b: 20 requests/min, 20 requests/day, 200000 tokens/day
- **Card:** 不需要:未绑支付方式时免费档即生效
- **Phone:** 官方页面未写明
- **Watch out:** All models are preview models for evaluation and experimentation, not production, and may be removed at short notice
- **Official:** [https://docs.sambanova.ai/docs/en/models/rate-limits](https://docs.sambanova.ai/docs/en/models/rate-limits)
- **Checked:** 2026-12-13

### Vercel AI Gateway

- **What you get:** 免费档每月含 $5 AI Gateway 额度
- **Limits:** A subset of models only; lower per-model rate limits (429 when exceeded); the credit starts with your first request
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Watch out:** Buying credits moves your team to the paid tier
- **Official:** [https://vercel.com/docs/ai-gateway/pricing](https://vercel.com/docs/ai-gateway/pricing)
- **Checked:** 2026-12-13

### Voyage AI(embeddings 与 rerank)

- **What you get:** voyage-4 embedding 模型按账号前 200 million token 免费
- **Limits:** One-time per account, then billed per token; rerank-3 also has 200 million free tokens
- **Card:** 免费 token 不需要;加上可提高速率上限,免费 token 仍然适用
- **Phone:** 官方页面未写明
- **Watch out:** Embeddings and reranking only, no chat models
- **Official:** [https://docs.voyageai.com/docs/pricing](https://docs.voyageai.com/docs/pricing)
- **Checked:** 2026-12-13

### Modal

- **What you get:** $0 Starter 计划每月 $30 免费额度
- **Limits:** Usable for compute and Modal's model APIs; Starter allows 250 containers and 10 GPUs at once; usage beyond the credits is billed
- **Card:** 需要:在 Modal 登记支付方式才可用
- **Phone:** 官方页面未写明
- **Watch out:** You are auto-charged monthly for usage beyond the credits; set a spend budget
- **Official:** [https://modal.com/pricing](https://modal.com/pricing)
- **Checked:** 2026-12-13

### AssemblyAI(语音转文字)

- **What you get:** 语音转文字 API 的免费档
- **Limits:** Up to 185 hours of pre-recorded and up to 333 hours of streaming transcription
- **Card:** 不需要
- **Phone:** 官方页面未写明
- **Watch out:** Speech and audio models only, then pay-as-you-go
- **Official:** [https://www.assemblyai.com/pricing](https://www.assemblyai.com/pricing)
- **Checked:** 2026-12-13

## Trials and one-time credits

### Cerebras

- **What you get:** 新账号 $5 免费额度
- **Limits:** Credits expire 30 days after they are granted; no permanently free tier
- **Card:** 需要:已验证的支付方式
- **Phone:** 官方页面未写明
- **Official:** [https://inference-docs.cerebras.ai/support/rate-limits](https://inference-docs.cerebras.ai/support/rate-limits)
- **Checked:** 2026-12-13

### Alibaba Cloud Model Studio

- **What you get:** 每模型有免费配额,通常 1 million token
- **Limits:** Valid for 90 days; Singapore region only
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Watch out:** When the quota runs out billing switches to pay-as-you-go unless you enable Free Quota Only (disabled by default); re-registering a new account does not grant a new quota
- **Official:** [https://www.alibabacloud.com/help/en/model-studio/new-free-quota](https://www.alibabacloud.com/help/en/model-studio/new-free-quota)
- **Checked:** 2026-12-13

### SiliconFlow

- **What you get:** $1 免费额度起步
- **Limits:** Not stated on the official pages we read
- **Card:** 官方页面未写明
- **Phone:** 官方页面未写明
- **Official:** [https://www.siliconflow.com/pricing](https://www.siliconflow.com/pricing)
- **Checked:** 2026-12-13

### AI21(Jamba 模型)

- **What you get:** $10 试用额度
- **Limits:** Valid for 7 days
- **Card:** 不需要
- **Phone:** 官方页面未写明
- **Official:** [https://www.ai21.com/pricing/](https://www.ai21.com/pricing/)
- **Checked:** 2026-12-13

### Deepgram(语音转文字、文字转语音)

- **What you get:** $200 免费额度
- **Limits:** No expiration, no minimums; then pay-as-you-go
- **Card:** 不需要
- **Phone:** 官方页面未写明
- **Watch out:** Speech, voice agent and audio models only
- **Official:** [https://deepgram.com/pricing](https://deepgram.com/pricing)
- **Checked:** 2026-12-13

### Google Cloud Free Trial

- **What you get:** 新 Google Cloud 账号 $300 欢迎额度
- **Limits:** Valid for 90 days
- **Card:** 需要:信用卡或其它支付方式;部分国家还会验证银行账户
- **Phone:** 官方页面未写明
- **Watch out:** For sign-ups or upgrades on or after November 16, 2026 the $300 can't pay for Gemini platform (Vertex AI) services, and it never covers Gemini API costs in AI Studio. For free Gemini, use the AI Studio free tier instead.
- **Official:** [https://docs.cloud.google.com/free/docs/free-cloud-features](https://docs.cloud.google.com/free/docs/free-cloud-features)
- **Checked:** 2026-12-13

## On many old lists, but retired or not free for API use

- **Mistral:** Free mode has no API usage. You can create API keys, but model requests fail until you enable pay-as-you-go with prepaid credits or move to a plan that includes API usage: Pro or Team. ([source](https://docs.mistral.ai/admin/billing-usage/usage-limits), checked 2026-12-13)
- **Together AI:** No free trial: a minimum $15 credit purchase is required. ([source](https://docs.together.ai/docs/billing-credits), checked 2026-12-13)
- **Chutes:** Prepaid balance: add credits in Billing and pay per request; no free tier listed. ([source](https://chutes.ai/pricing), checked 2026-12-13)
- **Hugging Face Inference Providers:** Monthly credits for free users: None. Buy credits or upgrade to PRO. ([source](https://huggingface.co/docs/inference-providers/pricing), checked 2026-12-13)

## 近期变动(来自官方 changelog)

### Gemini API:旧模型名现在路由到新模型

Google's Gemini API changelog: since December 1, 2026, API requests to gemini-2.5-flash automatically route to gemini-3.5-flash-lite, and requests to gemini-2.5-pro route to gemini-3.8-flash; gemini-2.5-flash-lite is not deprecated and remains available. From December 15, 2026, Gemini 4 Argon can no longer be selected in Google AI Studio and API requests to gemini-4-argon route to gemini-4-carbon.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Effective December 1, 2026, API requests to gemini-2.5-flash automatically route to gemini-3.5-flash-lite” / “API requests to gemini-2.5-pro automatically route to gemini-3.8-flash” / “gemini-2.5-flash-lite is not deprecated and remains available through the API” / “Effective December 15, 2026, Gemini 4 Argon will no longer be available to select in Google AI Studio” / “All API requests to gemini-4-argon will automatically route to gemini-4-carbon”
- **Checked:** 2026-12-13

更正与更新:[加入频道](https://t.me/+NIpC1LxUO6xjMTQ1)
