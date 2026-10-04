# MoveMate project notes

## OpenAI access

MoveMate does not use a shared server-side `OPENAI_API_KEY`. The rule-based guide works without a key. Visitors may enter their own OpenAI API key in the assistant to enable AI chat and generated voice.

The key is held in browser session storage and sent in the `x-openai-api-key` request header only for AI chat and voice calls. The server forwards it to OpenAI for that request and does not persist it. Tell users clearly that requests pass through the MoveMate server and usage is billed to their OpenAI account. Never log, commit, or expose API keys.

## Assistant behavior

Keep MoveMate's deterministic settlement plan and task completion logic authoritative. Use OpenAI only to phrase conversational guidance when a visitor supplies their own API key; otherwise use the free demo guide. Keep API keys out of URLs, request bodies, analytics, and error messages.
