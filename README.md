# Settlement discovery engine

Reads public comments about shared expenses, tags why they stay unsettled, and ranks the reasons as opportunities.

- `index.html`: loads comments, shows counts, ranking and proof
- `api/analyze.js`: calls the Gemini API (free tier) or the Claude API, and removes any reason without an exact quote
- `data.json`: the public comments collected, without usernames

## Deploy on Vercel
1. Import this repository. Framework preset: Other. No build command.
2. Add an environment variable called `GEMINI_API_KEY` (or `ANTHROPIC_API_KEY`). Never commit the key.
3. Deploy. Anyone with the link can run an analysis and use up the key's limit.
