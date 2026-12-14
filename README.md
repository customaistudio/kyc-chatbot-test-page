# KYC chatbot: test page

A single static page (`index.html`, no build step) for testing the KYC onboarding chatbot. It loads the
Voiceflow chat widget embedded in the page, the way the platform will:

- the conversation is kept in the browser, so a reload continues the chat (`persistence: 'localStorage'`);
- messages appear at once, without the typing animation (`streamingDisabled: true`);
- "Start a new test" clears the saved conversation and loads a fresh chat.

It runs the current development build of the agent. Use fake test data only.

## Deploy

Vercel: import this repository, framework preset "Other", no build command, no output directory.
Every push to `main` redeploys the page.
