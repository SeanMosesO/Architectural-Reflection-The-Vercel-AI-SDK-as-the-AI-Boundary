Word count: 277 (body text, excluding heading)

## Architectural Reflection — The Vercel AI SDK as the AI Boundary

In MedBridge AI, the Vercel AI SDK sits between the React UI and the provider, not as a thin wrapper but as the boundary that normalizes everything AI-specific.

The lifecycle starts in the browser: a clinician types a triage question and submits it from a client component. That component calls a Next.js App Router route handler at `/api/chat`, not the provider directly. The route handler invokes the SDK, which builds the provider-specific request, handles authentication, token counting, and streaming-protocol differences, and opens the stream. Tokens return from OpenAI, are normalized by the SDK into a single streaming protocol, and flow back through the route handler as a `ReadableStream` to the browser.

I used two primitives deliberately. `useChat` manages message state, input, and loading, so I did not hand-roll streaming over `fetch`. It still leaves UI rendering, error UX, and retry behaviour to me. `streamText` on the server produces the token stream and lets me attach system instructions for safe, structured triage guidance. I also configured `tool()` for a symptom-lookup helper, so the model can request structured data instead of inventing it.

Because of the SDK, I moved all provider logic out of components and into route handlers. Components never see API keys, model names, or provider payloads; they only handle messages and UI state. That kept the client lean and made switching providers a server-side change.

The trade-off is coupling to the SDK's route shape. `useChat` expects a compatible `/api/chat` endpoint and streaming response. That fits MedBridge AI's chat-first triage flow, but it would be awkward for background jobs or non-chat workflows, where a plain `generateObject` call or queue would fit better than a streaming chat route.
