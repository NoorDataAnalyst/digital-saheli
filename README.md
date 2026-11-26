# Digital Saheli: adding AI (no coding needed)
Folder: index.html (the app) + api/ai.js (private AI helper). Both must live on the SAME host.

1. Get a key: Gemini at https://aistudio.google.com (free tier) or Grok at https://console.x.ai. Check current free limits and data-use terms first.
2. Make a free account at https://vercel.com and a free GitHub account.
3. On GitHub: New repository -> "uploading an existing file" -> drag in everything in this folder (index.html, api, README) -> Commit.
4. On Vercel: Add New -> Project -> import that repository -> before Deploy open Environment Variables and add:
   AI_PROVIDER = gemini (or grok)
   GEMINI_API_KEY = your key   (or XAI_API_KEY for Grok)
   GEMINI_MODEL = a current model name from Google's docs (or XAI_MODEL for Grok)
5. Deploy. Open your Vercel link, tick the optional AI checkbox at the bottom of any page, then try Check or What Should I Do.
Never paste your key into index.html or share it in chat. If a key leaks, delete it in the provider's console and make a new one.
If the AI is off, missing or failing, the app silently keeps using its built-in rules.
Limits: rate limit is in-memory and basic; untested with live keys; model names change, so verify them in the provider docs.
