# Spam I Am MCP server

**Spam I Am checks whether your outbound phone numbers show "Spam Risk" or "Scam Likely" on real AT&T, Verizon and T-Mobile phones.** Connect it to any MCP client, and your agent can start a check, call our test lines from the number, and read back what each carrier's phone displayed: the label, the caller name and a screenshot.

Spam I Am checks labels only. It doesn't remove spam labels or guarantee a clean number, and you may only check numbers you own or are authorized to use.

This repository is the public listing for the hosted server. The server itself runs at the address below; there's nothing to install.

## Connect

- **Address:** `https://ismynumberspam.com/mcp`
- **Transport:** Streamable HTTP
- **Key:** optional. The first 3 numbers you check work without one. To use a key, send `Authorization: Bearer sia_...`. You make keys on your Balance page, or your agent gets one when you approve its request.

Claude Code:

```bash
claude mcp add --transport http spam-i-am https://ismynumberspam.com/mcp
```

Other clients: add a remote (HTTP) MCP server with the address `https://ismynumberspam.com/mcp`. Full setup: https://ismynumberspam.com/docs/mcp

## Tools

| Tool | What it does |
|---|---|
| `get_coverage` | Which carriers are online, prices and the dialing window |
| `start_check` | Starts a check for a number. Returns the test line to call for each carrier |
| `get_check` | Each carrier's result: the label, caller name, flagged or not, and a screenshot link |
| `report_call_problem` | Tells us why a carrier got no call, such as what the calling platform reported. Free |
| `request_approval` | Gets a link for you to approve spending. You sign in, add funds if needed and approve |
| `get_approval` | Whether you approved. Once you have, a keyless agent receives its key here |
| `get_balance` | Your balance and the key's monthly spending (needs a key) |

## Pricing

The first 3 numbers you check are free, with no sign-up or key. After that, a check costs $0.25 for one carrier or $0.40 for two or three, from a prepaid balance (add funds from $10). You're only charged when a result comes back. Agents never pay on their own: they ask you to approve spending.

Details: https://ismynumberspam.com/pricing

## Links

- Website: https://ismynumberspam.com
- MCP docs: https://ismynumberspam.com/docs/mcp
- Pricing: https://ismynumberspam.com/pricing
- Coverage: https://ismynumberspam.com/coverage

## Listings

- Official MCP Registry: `com.ismynumberspam/spam-i-am`
- Glama: https://glama.ai/mcp/connectors/com.ismynumberspam/spam-i-am
- mcpservers.org: https://mcpservers.org/servers/ismynumberspam-com-docs-mcp

---

© 2026 Spam I Am. All rights reserved.
