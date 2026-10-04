# MoveMate

MoveMate is an AI relocation companion that turns the move to Abu Dhabi into a structured journey, with a personalized plan, document guidance, and settlement support.

## Try it

The rule-based move guide works without an API key. To enable AI chat and generated voice, open the assistant, paste your own OpenAI API key, and keep it in that browser tab. Each visitor supplies and pays for their own OpenAI API usage; this project does not provide or use a shared owner key.

The key is kept in the browser's session storage and sent with AI requests to the MoveMate server, which forwards it to OpenAI. MoveMate does not save the key server-side. Clear the key field or close the browser tab to remove the saved session key. Do not use a key you are not willing to send through this app's server.

## Run locally

Install dependencies with `pnpm install` and start the app using the workspace's standard development command. No `OPENAI_API_KEY` server secret is required; each user enters their own key in the assistant.
