# !DealMart — $100M Conversion Version + AI Deal Assistant

## Run locally
```bash
npm install
npm run dev
```

## Replace the logo
Put your real logo at:
- `src/assets/idealmart-logo.svg` (recommended) OR change imports to a PNG.

## AI Deal Assistant
This build includes a lightweight on-device assistant that:
- detects city names (Brampton, Toronto, etc.)
- detects grocery vs restaurant intent
- detects discount thresholds (e.g., "above 40%")
- extracts a short keyword query
Then it applies filters and scrolls you to the deals.

To connect a real LLM later, you can replace `AIDealAssistant.jsx` logic with an API call.
