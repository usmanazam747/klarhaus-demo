# KlarHaus: bilingual site with a RAG chatbot and an n8n quote flow

[![CI](https://github.com/usmanazam747/klarhaus-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/usmanazam747/klarhaus-demo/actions/workflows/ci.yml)

A demo for a **fictional** Bremen cleaning company.

**Live demo: https://klarhaus-demo.vercel.app** (hosted without an LLM key, so the chatbot quotes the best-matching FAQ entry; quote requests are not stored).

![Chat widget answering with a source link](docs/screenshots/klarhaus-chat.png)

| Feature | How it works |
|---|---|
| Business website | 4 pages in German and English, mobile-first, quote form, WhatsApp button, map that loads only after consent |
| RAG chatbot | BM25 retrieval over the FAQ, answer written by Claude with links to its sources; falls back to quoting the best FAQ entry when no API key is set; says "I don't know" without calling a model when nothing matches |
| Quote automation | The form posts to an n8n webhook: AI summary and price estimate, row in Google Sheets, email alert |

Stack: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, `@anthropic-ai/sdk`, n8n. No database.

```mermaid
flowchart LR
  V[Visitor] --> S[Next.js site]
  S -->|question| R[BM25 retrieve<br/>12 FAQ entries]
  R -->|top 3 + sources| L[Claude]
  R -->|no match| N[Polite 'I don't know']
  S -->|quote form| H[n8n webhook]
  H --> A[AI summary + price] --> G[Google Sheets] & M[Email alert]
```

## Run locally

Installs the dependencies, then starts the dev server on port 3170.

```bash
npm install
```

```bash
npm run dev -- -p 3170
```

Open http://localhost:3170. It redirects to `/de` (or `/en` for an English browser).

Checks: typecheck, lint, the retrieval test, and a production build.

```bash
npx tsc --noEmit && npm run lint && npm test && npm run build
```

## Environment

Copy `.env.example` to `.env.local`. Both values are optional:

- `ANTHROPIC_API_KEY`: without it the bot answers in **extractive mode**, quoting the best-matching FAQ entry word for word. With it, `src/app/api/chat/route.ts` sends the top 3 entries to `claude-opus-5-5` (effort `low`, server-side refusal fallback on) and asks for a short answer that cites them.
- `N8N_WEBHOOK_URL`: without it quote requests are validated and only logged to the server console.

## How the chatbot works

1. `src/lib/retrieve.ts` scores the 12 FAQ entries with a small BM25 keyword search (German compounds such as "Grundreinigung" match "Reinigung").
2. Nothing relevant found: a polite "I don't know, use the quote form" answer, without calling a model.
3. Otherwise the top entries go to Claude (or are quoted directly), and the widget links each source to its FAQ entry on `/leistungen`.

Swap step 1 for pgvector embeddings once the knowledge base grows beyond a few hundred chunks; the route stays the same.

## The n8n flow for quote requests (build it in your n8n)

The form sends JSON: `name, email, phone, service, size, frequency, date, message, lang, receivedAt`.

1. **Webhook** node: method `POST`, path `klarhaus-quote`, respond "Immediately". Put its production URL into `N8N_WEBHOOK_URL`.
2. **Anthropic** node, or **HTTP Request** with your Anthropic credential: ask for a 2-sentence German summary plus a rough price from the price list, e.g. *"Fasse diese Reinigungsanfrage in 2 Sätzen zusammen und schätze den Preis anhand der Preisliste: {{ JSON.stringify($json.body) }}"*.
3. **Google Sheets**, Append row: date, name, email, service, m², summary.
4. **Gmail** or **Send Email**: an alert to yourself with the summary and a reply link.

## Notes

- The site is `noindex` because the company is fictional.
- Swapping the retrieval step for pgvector embeddings is the upgrade path once the knowledge base grows; the route stays the same.
