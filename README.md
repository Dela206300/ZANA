# ZANA — Business Development Intelligence

**Tagline:** Know More. Grow Faster.

ZANA is a business development workspace prototype. It includes a responsive website and an AI-powered agent for growth strategy, sales outreach and market-research planning.

## Included in Version 1

- Responsive ZANA dashboard and brand presentation
- Business development agent
- Growth strategy generator
- Sales outreach drafting (never sends messages)
- Market research framework
- Secure server-side OpenAI API integration
- Vercel deployment configuration

## Important product limitation

This version does **not** include live lead databases, live tender feeds, web search, contact verification, CRM sync, user accounts, subscription billing or autonomous email sending. It does not claim to have found real companies or tenders. Those require separate integrations and controls.

## Deploy to Vercel

1. Extract the ZIP file.
2. Create a new GitHub repository named `zana-business-development`.
3. Upload all files and folders from this project to the repository root. The `api` folder must be at the root, not inside `public`.
4. In Vercel, choose **Add New → Project**, import the GitHub repository, and deploy. No build command is required for this static site plus Vercel Function.
5. In the Vercel project, open **Settings → Environment Variables**.
6. Add `OPENAI_API_KEY` with your API key. Optionally add `OPENAI_MODEL` if you want to select a different model available to your account.
7. Redeploy after adding the variables.
8. Open your deployment URL. The status in the top-right should show **Agent connected**.

## Local development

Requires Node.js and a Vercel account/CLI.

```bash
npm install
cp .env.example .env.local
# Edit .env.local and add your real OPENAI_API_KEY
npx vercel dev
```

Open the local URL shown by Vercel.

## Security before public launch

- Do not commit `.env.local` or expose the API key in browser code.
- Add authentication, per-user quotas, abuse protection and request logging before opening the agent to the public.
- Add a privacy notice and terms before collecting customer data.
- Keep human approval before sending sales messages or submitting bids.
- Integrate only permitted data sources and display source links, retrieval dates and verification status.
- Add payment processing only after checking provider availability and business eligibility in your country.

## Project structure

```text
zana-business-platform/
├── api/
│   └── agent.js
├── public/
│   ├── app.js
│   └── styles.css
├── index.html
├── package.json
├── vercel.json
├── .env.example
├── .gitignore
└── README.md
```
