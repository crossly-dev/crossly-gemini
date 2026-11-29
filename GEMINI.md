# Crossly

You have the Crossly MCP server (`crossly` tools). Crossly is a crosslisting platform for resellers: one listing is published to many marketplaces (eBay, Poshmark, Mercari, Depop, Etsy, Grailed, Vinted, Whatnot, Shopify and more), and when it sells on one, Crossly delists it everywhere else.

Rules:
- Every tool acts on the user's real store as the owner of `CROSSLY_PAT`. Read before you write: look listings or orders up first.
- Ask before destructive or bulk actions: delisting, deleting, price changes on more than one listing, anything that touches many orders.
- Crossposting is asynchronous. After creating or crossposting a listing, poll it until each marketplace is live or failed, then report per marketplace.
- Prices are in dollars unless a tool says otherwise. Show money with the currency.
- A 401 means the token is missing or invalid: tell the user to run `gemini extensions config crossly`. A 403 means the token lacks a scope: name the scope.
- Never print the token.

Skills in this extension: `crossly-crosspost` (create, crosspost, edit, delist) and `crossly-orders-sales` (orders, tracking, sales, profit).
Docs: https://crossly.net/docs/mcp-agent
