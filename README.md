# Tallal AI — Multi-Model Chatbot

A Vercel-ready chatbot that routes one conversation interface to OpenAI, Claude, Gemini, or Perplexity Search through server-side API adapters.

## Case study

**Problem:** A chatbot UI becomes more useful when users can compare providers and switch capabilities without changing the product surface.

**Approach:** The frontend sends a provider, prompt, and bounded conversation history to `/api/chat`. The serverless route selects the provider adapter, keeps API keys in environment variables, normalizes the response, and returns citations when the search provider supplies them.

**Result:** The project demonstrates multi-provider integration, API boundary design, input limits, provider-specific request formats, and deployment-aware secret handling in a small standalone product.

## Architecture

```text
responsive UI → /api/chat → provider adapter → normalized response
                                  ├─ OpenAI
                                  ├─ Anthropic
                                  ├─ Gemini
                                  └─ Perplexity Search + citations
```

## What is implemented

- Provider selector for OpenAI, Claude, Gemini, and Perplexity Search.
- Serverless `POST /api/chat` endpoint.
- Bounded history and prompt length before provider calls.
- Provider keys read only from server-side environment variables.
- Explicit errors for missing configuration and unsupported providers.
- Responsive standalone interface with an embed path.

## Run locally

```bash
npm install
npx vercel dev
```

Copy `.env.example` to `.env.local`, add the provider keys you plan to use, and never commit that file.

## Deploy

The repository is structured for Vercel. The API route is `api/chat.js`; the UI is `index.html`.

## Engineering decisions

- **One route, multiple adapters:** keeps the client independent from provider-specific payloads.
- **Server-side secrets:** the browser never receives provider keys.
- **Bounded context:** limits the amount of conversation data sent to external APIs.

## Limitations and next steps

The demo needs production hardening before public use, including authentication, rate limiting, stricter CORS, provider timeouts, usage tracking, and automated tests for adapter failures.

## Stack

JavaScript · serverless functions · Vercel · REST APIs · HTML/CSS

## Author

Built by **Kiani Tallal**.
