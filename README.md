# RentSafe web app

- index.html: the website (works on phone and PC)
- functions/api/check.js: small server code that calls Gemini and hides your API key
- package.json: tells Cloudflare this is a normal project

Deploy on Cloudflare Pages (free):
1. Put all these files in a GitHub repo.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git > pick the repo.
3. Framework preset: None. Build command: leave empty. Output directory: /
4. Settings > Variables and Secrets > add ONE key as type Secret:
   - GROQ_API_KEY (from console.groq.com), or
   - GEMINI_API_KEY (from Google AI Studio).
   If both are set, Groq is used.
5. Redeploy. Open the *.pages.dev link.

Optional: add GROQ_MODEL or GEMINI_MODEL to change the model without editing code.
The model must accept image input if you want photo upload to work.
