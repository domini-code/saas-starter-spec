# Module: ai-claude

Active when `scope.ai.enabled == true`.

## Deps

```bash
pnpm add @anthropic-ai/sdk ai @ai-sdk/anthropic
```

- `@anthropic-ai/sdk` — official SDK (use for fine control,
  `cache_control`, batch)
- `ai` + `@ai-sdk/anthropic` — Vercel AI SDK (ergonomic streaming UI)

## Env vars

```
ANTHROPIC_API_KEY=sk-ant-...
```

Default model: `claude-sonnet-4-6` (cost/quality sweet spot). For
complex agents: `claude-opus-4-7`. For simple/high-volume tasks:
`claude-haiku-4-5-20251001`.

## Files

### `src/lib/anthropic.ts`

```ts
import Anthropic from "@anthropic-ai/sdk";
import { env } from "@/lib/env";

export const anthropic = new Anthropic({ apiKey: env.ANTHROPIC_API_KEY });

export const MODELS = {
  fast: "claude-haiku-4-5-20251001",
  balanced: "claude-sonnet-4-6",
  smart: "claude-opus-4-7",
} as const;

// Long, stable system prompt with cache_control (5-min TTL)
export const SYSTEM_PROMPT = [
  {
    type: "text" as const,
    text: `You are the assistant for AppName.\n[...long stable context...]`,
    cache_control: { type: "ephemeral" as const },
  },
];
```

### `src/app/api/chat/route.ts` — streaming with Vercel AI SDK

```ts
import { anthropic } from "@ai-sdk/anthropic";
import { streamText } from "ai";

export async function POST(req: Request) {
  const { messages } = await req.json();
  const result = streamText({
    model: anthropic("claude-sonnet-4-6"),
    messages,
    system: "...",
  });
  return result.toDataStreamResponse();
}
```

### `src/components/chat.tsx` — client with `useChat`

```tsx
"use client";
import { useChat } from "ai/react";

export function Chat() {
  const { messages, input, handleSubmit, handleInputChange } = useChat();
  return (
    <form onSubmit={handleSubmit}>
      {messages.map((m) => <div key={m.id}>{m.role}: {m.content}</div>)}
      <input value={input} onChange={handleInputChange} />
    </form>
  );
}
```

## Conventions

- **Prompt caching mandatory** for system prompts >1024 tokens.
- **Never** expose the API key to the client.
- **Rate limit** per user (if `rateLimit` active): `10 msg / min`.
- **Logging**: capture `usage.input_tokens`, `usage.output_tokens`,
  `usage.cache_read_input_tokens`, `usage.cache_creation_input_tokens`
  per request.

## Cross-integrations

- **Auth**: require `userId` at `/api/chat`.
- **Rate limit**: wrap the endpoint.
- **Usage tracking**: log tokens per request (see `usage-tracking`
  module).
- **Error tracking**: wrap with `captureException`.

## Docs

- https://docs.claude.com/en/api/overview
- https://docs.claude.com/en/docs/build-with-claude/prompt-caching
- https://sdk.vercel.ai/docs/getting-started/nextjs-app-router
