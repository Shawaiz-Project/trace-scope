# Trace Scope

Measure network latency and transfer speeds, inspect IP information and review test history.

## Local development

1. Follow the [FastAPI setup](backend/README.md) and start the API.
2. In the repository root, set `VITE_API_URL`, `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env.local`. Vite exposes these values to browsers. Use only a publishable client key.
3. Run `npm ci` followed by `npm run dev`. Open the address printed by Vite.
4. Run `npm run lint` and `npm run build` before submitting changes.

Check reports for IP and location details before sharing them.
