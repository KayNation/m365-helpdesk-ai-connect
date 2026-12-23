# 365 Desk — AI Connect support lab

Independent sample project prepared with AI assistance for the TensorPass Support Specialist application. It demonstrates a small, searchable Microsoft 365 knowledge base and an integration with TensorPass's real AI Connect JavaScript SDK (0.1.26); it is not a production support system, a Microsoft product, or work performed for an actual customer.

[Live public demo](https://m365-helpdesk-ai-connect.kayode-aro-4307.chatgpt.site/)

## What it does
- Five fictional support articles: Outlook sign-in and mail flow, OneDrive sync, SharePoint link permissions and onboarding.
- The catalog is searchable even if no AI wallet is installed.
- AI Connect detects the visitor's wallet; the visitor chooses and authorizes their own AI account. No API key or password form is supplied by the demo.
- The model may search article IDs and fetch a specific article through two read-only, in-memory tool functions. It cannot change any Microsoft 365 account or record.
- Connection states, retry and error guidance, disconnect/sign-out, and explicit unavailable results. Never enter real account or customer data.

## Run
Download and extract [the complete source and compiled demo](M365-Helpdesk-AI-Connect-source.zip), then open the extracted `tensorpass-helpdesk/` folder.
```sh
npm ci
npm test
npm run dev
```
The hosted demo uses a public site identifier. For a separate deployment, obtain your own public site key from TensorPass's [site owners page](https://plan.tensorpass.app/sites), then copy .env.example to .env.local and enter that public identifier. Without a site key, the wallet/OpenRouter connection path is available, but the SDK's site-key-only features such as free guest answers and TensorPass sign-in are not enabled. Guest answers are intentionally limited by TensorPass; no paid subscription or provider key is included. To use the actual AI, authorize a supported account using the official wallet or supported sign-in flow; usage may count against that account. No live AI output is simulated.

## QA
The hosted test was performed on December 23; see [TESTING.md](TESTING.md) for the exact observed provider response.
```sh
npm test
npm run build
```
Fifteen unit checks cover exact lookup, unsupported and malformed tool requests, and UI presentation states including no wallet and a declined connection. The public site and authenticated TensorPass answer path were separately verified. A guest request was refused; the earlier error remains documented. See TESTING.md for exact results and remaining checks.

## References
- [TensorPass JavaScript quickstart](https://tensorpass.app/docs/quickstart/javascript)
- [TensorPass React quickstart: tools served from memory](https://tensorpass.app/docs/quickstart/react)
- [Site key guide](https://tensorpass.app/docs/quickstart/site-key)
- [Microsoft sharing and permissions](https://support.microsoft.com/en-us/onedrive/sharepoint/manage-sharing-and-permissions-in-onedrive-and-sharepoint)

## Troubleshooting sample

**Report:** User cannot connect AI on the first visit.  
**Triage:** Check the actual connection state. If no wallet was detected, offer the independent knowledge base immediately; then guide the user to install/unlock their wallet and reload. If approval has been declined, explain that connecting requires voluntary approval. Do not request credentials or pretend to connect on the visitor's behalf.  
**Verification:** Once the user opts in, confirm the connected provider, ask a fictional question and inspect the source article ID. Revoke access via disconnect and confirm that new AI requests are gated. No real data should be used.
