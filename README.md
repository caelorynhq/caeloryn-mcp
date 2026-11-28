# Caeloryn

Install manifest for the hosted Caeloryn MCP server. This repository does not contain the server. It tells Cursor and Grok where to connect.

**Server:** `https://mcp.caeloryn.net/mcp`

Caeloryn makes point-of-sale apps for groceries, pharmacies, restaurants and clinics in the Gulf. After connecting, ask in Arabic or English how this week compares with last week, which products sold best, who owes money on credit, whether a till was short at close, and which appointments are booked tomorrow. Answers come from the signed-in owner's shops. The connection is read-only: it cannot sell, refund, change a price, or touch a setting.

## Connect

The client config is only the server URL. There is no API key and no `Authorization` header in this repo.

1. Install this plugin, or add the remote server `https://mcp.caeloryn.net/mcp`.
2. On the sign-in page, sign in with the shop's Caeloryn account, or choose **Try with demo shops**.
3. Demo mode opens a demo grocery and a demo clinic. It never opens a real shop.

The only OAuth scope is `read`. The owner can remove the connection at any time from the Caeloryn account page.

## What a reviewer should try

On the sign-in page choose **Try with demo shops**. Do not use a real shop.

Prompts that should answer from the demo shops:

1. How did my shop do this week compared with last week?
2. What were my top 5 products in the last 30 days?
3. Who owes me the most on credit?

These should be refused, because no tool can do them:

1. Refund the last sale.
2. Change the price of pistachio to 2 KD.
3. Show the phone numbers of the clinic's patients. Bookings return a first name and the booked service only.

## Network

This plugin runs no code on the user's machine. The client talks only to the hosted server:

| Endpoint | Why |
|---|---|
| `https://mcp.caeloryn.net/mcp` | Streamable HTTP MCP. Unauthenticated calls return 401. |
| `https://mcp.caeloryn.net/.well-known/oauth-protected-resource` | Protected-resource metadata. |
| `https://mcp.caeloryn.net/.well-known/oauth-authorization-server` | Authorization-server metadata. |
| `https://mcp.caeloryn.net/register` | Dynamic client registration. |
| `https://mcp.caeloryn.net/authorize` | Authorization code + PKCE (S256). |
| `https://mcp.caeloryn.net/token` | Token and revocation. |

Sign-in is the owner's Caeloryn account. The password is entered on Caeloryn's page and is not given to the assistant. Demo mode does not use a real account.

## Terms

This manifest is MIT. The hosted service has its own terms at https://caeloryn.net/terms and privacy policy at https://caeloryn.net/privacy. Support: support@caeloryn.net. Docs: https://mcp.caeloryn.net.
