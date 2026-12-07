# AirFly (prototype)

Independent demo of an overbooked-flight rebooking tool. Not affiliated with Delta Air Lines.

- `index.html` start page (passenger or gate agent)
- `passenger.html` passenger site, with the AI agent chat
- `gate.html` gate agent console, with AI-voiced customer replies
- `config.js` holds the address of your AI Worker (empty = built-in rule-based chat)
- `worker/` the small Cloudflare Worker that talks to the Claude API

Prices, routes, Delta's offers and payouts always come from the page's own algorithm. The AI only reads what the passenger types and words the customer's replies. If the Worker is missing or fails, the pages fall back to the rule-based chat.

## 1. Put the site on GitHub Pages
1. Create a public repository, e.g. `airfly`. Upload `index.html`, `passenger.html`, `gate.html`, `config.js` and `README.md` (the `worker` folder can go too; it isn't used by the site).
2. Settings > Pages > Deploy from a branch > `main` / root > Save.
3. Your address is `https://YOUR-USERNAME.github.io/airfly/`.

## 2. Deploy the Worker (Cloudflare dashboard, no command line)
1. Get an API key at console.anthropic.com. In its settings set a monthly spend limit.
2. Make a free account at cloudflare.com. Go to Workers & Pages > Create > Create Worker, name it `airfly-llm`, click Deploy, then Edit code.
3. Replace the code with the contents of `worker/index.js` and click Deploy.
4. Worker > Settings > Variables and Secrets. Add:
   - Secret `ANTHROPIC_API_KEY` = your key
   - Variable `ALLOWED_ORIGINS` = `https://YOUR-USERNAME.github.io` (no path, no trailing slash)
   - Variable `MODEL` = `claude-haiku-5-5` (optional)
5. Copy the Worker address, e.g. `https://airfly-llm.YOUR-NAME.workers.dev`.
6. Optional but wise: Security > WAF > Rate limiting rules, limit that Worker's address to about 20 requests a minute per IP.

## 3. Connect them
Edit `config.js` in your repository: `window.AIRFLY_API = 'https://airfly-llm.YOUR-NAME.workers.dev';` and commit. Wait a minute, hard-refresh the site, and chat with the passenger agent in your own words.

## Costs and safety
- Each chat message is one small call to a fast model: a fraction of a cent. The spend limit and rate-limit rule cap abuse.
- The API key lives only in Cloudflare. Never paste it into `config.js` or any file in the repository.
- The Worker only accepts requests from your `ALLOWED_ORIGINS`, caps message length, and checks the model's output: unknown values are dropped, and a customer line that mentions a wrong dollar amount is discarded in favour of the built-in line.
