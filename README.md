# Arbitralis

Connect Grok Bot and Cursor to your Arbitralis office for extrajudicial notifications, Lexi negotiations and digital arbitration.

## What it does

- Extrajudicial notifications: look up templates, batches and notifications, with delivery tracking per channel, and prepare notification drafts for review.
- Lexi negotiations: follow status, timeline, messages, pending tasks and batches, and pause a negotiation.
- Digital arbitration: look up arbitral cases (events, documents and tasks as metadata only) and prepare arbitral drafts from uploaded files.

Actions that reach other people (sending notifications, starting, resuming or closing negotiations, filing an arbitral case) run when called. Review the preview when one is available and approve each action. The connector does not transfer money or make payments, and it does not provide legal advice.

Notifications are sent from the user's own Arbitralis office, with the sender identified, and recipients who have opted out are automatically skipped.

## Requirements

- An active Arbitralis account and membership in an active office. Notifications work on the Arbitralis Free plan; Lexi negotiations and digital arbitration require the corresponding paid module.
- A Viewer role can read. An Editor role or higher is needed to write or to run actions that reach other people.

## Connect

1. Install the plugin, or add the MCP server https://mcp.arbitralis.com.br/mcp as a custom connector.
2. Sign in on the Arbitralis authorization screen (OAuth) and authorize one office.
3. Try: "List my extrajudicial notification batches."

## Links

- Documentation: https://ajuda.arbitralis.com.br/docs/mcp/visao-geral
- Privacy policy: https://arbitralis.com.br/politica-de-privacidade
- Terms of use: https://arbitralis.com.br/termos-de-uso
- Support: suporte@arbitralis.com.br
