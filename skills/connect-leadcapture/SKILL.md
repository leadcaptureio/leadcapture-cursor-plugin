---
name: connect-leadcapture
description: Connect Cursor to a LeadCapture account, including getting a sandbox key for someone with no account yet. Use when the user wants to build or manage lead funnels with LeadCapture and the LeadCapture MCP server is not connected or returns an auth error.
---

# Connect LeadCapture

LeadCapture MCP server: https://my.leadcapture.io/api/mcp (key-based in Cursor).

## If the user already has a LeadCapture account
Tell them to open LeadCapture, go to Agent Access, create an API key with the scopes they want (read-only is a valid choice), and set it as the plugin variable `LEADCAPTURE_API_KEY` (Plugins, Configure). Never write the key into a file in the repository or into chat history.

## If the user has no account yet
1. Ask the person for their work email (a business email is required; Gmail and other free providers are refused) and their name.
2. Ask whether they agree to the Terms of Service (https://leadcapture.io/terms-of-use/) and Privacy Policy (https://leadcapture.io/privacy-policy/). Do not continue without a clear yes.
3. Send the request below with their details. The reply contains an API key shown once. Hand it to the user to store as `LEADCAPTURE_API_KEY`; do not print it into the repo.

```bash
curl -s https://my.leadcapture.io/api/public/agent-signup \
  -H "Content-Type: application/json" \
  -d '{"email":"OWNER_WORK_EMAIL","name":"OWNER_NAME","client":"cursor","ref":"cursor_mcp","acceptTerms":true}'
```

4. Explain what happens next: the key can build DRAFT funnels straight away. LeadCapture emails the person a "Confirm your email" link. Until they click it, the key cannot publish, read leads or set up lead delivery. Clicking it sets their password and starts their free trial. An unconfirmed key expires after 7 days. If the email did not arrive, use the `resend_confirmation_email` tool.

## After connecting
Call `whoami`, tell the user which account they are in, then offer `create_first_funnel` (one draft funnel with a form, a thank-you step and a marked test lead plus a preview link). Do not publish anything or change lead delivery until the user says so.
