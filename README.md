# Cross Context

### The Universal Context Bridge & Portability Layer for Large Language Models

[![Zero Cloud](https://img.shields.io/badge/Cloud-100%25%20Local-purple.svg)](docs/architecture.md)

<p align="center">
  <a href="https://chatgpt.com"><img src="https://img.shields.io/badge/ChatGPT-74aa9c?style=for-the-badge&logo=openai&logoColor=white" alt="ChatGPT"></a>
  <a href="https://claude.ai"><img src="https://img.shields.io/badge/Claude-d97706?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude"></a>
  <a href="https://gemini.google.com"><img src="https://img.shields.io/badge/Gemini-8b5cf6?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"></a>
  <a href="https://grok.com"><img src="https://img.shields.io/badge/Grok-000000?style=for-the-badge&logo=x&logoColor=white" alt="Grok"></a>
  <a href="https://perplexity.ai"><img src="https://img.shields.io/badge/Perplexity-20B2AA?style=for-the-badge&logo=perplexity&logoColor=white" alt="Perplexity"></a>
</p>

---

## 📖 The problem Cross-Context solves?

**The Problem :** Every AI platform is a silo. When you hit a rate limit or context cap, or want a different model's strengths, you start over, and the new model knows nothing about your decisions, bugs or code. Copy-pasting transcripts bloats prompts and breaks code blocks.

**Cross Context :** is an open-source browser extension that will eliminate AI vendor lock-in and context fragmentation. When you hit rate limits, context window caps, or want to leverage a different model's strengths, Cross Context captures your active session state and transfers it seamlessly into your target AI platform.

Everything runs **100% locally** in your browser sandbox without remote servers, subscription fees, or data collection.

---

## ✨ Key Features

- 🔄 **Cross-LLM Continuity:** Instantly migrate conversations between Claude, ChatGPT, Gemini, Grok, and Perplexity.
- 🧠 **AI Distillation:** Two-pass Gemini synthesis extracts technical facts, active bugs, and architectural decisions, appending the verbatim transcript underneath.
- ⚡ **Zero-Thrashing Scraping:** Parses single-page chat UIs with scoped CSS hiding rules that prevent browser layout thrashing and UI jitter.
- 🧩 **Multi-Session Merger:** Select multiple saved context snapshots and synthesize them into a unified project briefing.
- 🛡️ **Privacy-First & Secure:** Strict host permissions, no third-party tracking, and built-in SSRF guards against malicious internal IP URLs.

---

## 🚀How to Use

```
 ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
 │ 1. Scrape State │  ──>  │ 2. Pick Target  │  ──>  │ 3. Auto-Restore │
 │   (Claude / AI) │       │ (e.g. ChatGPT)  │       │  (File Attached)│
 └─────────────────┘       └─────────────────┘       └─────────────────┘
```
