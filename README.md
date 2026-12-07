# ShivAI V1 — VFX Video Studio

A dark futuristic starter website with a responsive interface, text-to-video and image-to-video input modes, duration selection (5 or 10 seconds), and a secure server-side generation endpoint placeholder.

## Run locally

1. Install Node.js (LTS).
2. Extract this folder.
3. Open a terminal in this folder and run:

   ```bash
   npm install
   cp .env.example .env
   npm start
   ```

4. Open `http://localhost:3000`.

## Important: generation is not connected yet

The UI and backend are a starter scaffold. `/api/generate` deliberately returns a setup message until a specific provider is selected and its official API adapter is implemented. Video providers use different request formats, job polling, upload methods, pricing and usage limits. Do not claim video generation works until a real provider adapter has been tested.

Hugging Face documents text-to-video inference and lists models/providers, but availability and billing depend on the selected provider: https://huggingface.co/docs/inference-providers/en/tasks/text-to-video

Hugging Face Spaces documentation explains free static hosting and the limits/costs of compute-backed Spaces: https://huggingface.co/docs/hub/spaces-overview

## Security

- Keep API keys only in server environment variables.
- Never put a secret key in `public/index.html` or frontend JavaScript.
- Before public launch, add authentication, rate limits, abuse protection, storage cleanup, upload validation, and clear privacy terms.
- Use provider services only with the account holder's permission and follow provider age and account requirements.
