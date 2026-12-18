<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/cbb5ce99-d3c6-4295-8114-9860d22edb5d

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`


## Simple portfolio admin

Open `/admin` to manage projects and work experience. The company name is entered as part of each experience entry.

Set `VITE_ADMIN_PASSWORD` in your local `.env` or Vercel project environment variables before building/deploying. If unset, the temporary default is `AliAdmin@2026!`; change it before publishing. This is only a front-end password gate, not secure authentication. Content edits are stored in the current browser's localStorage and do not sync across devices or browsers.
