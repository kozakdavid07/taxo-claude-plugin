---
name: connect-nav
description: Help a Taxo customer connect NAV, the Hungarian tax authority, to their Taxo account. Use when the user asks about eBevallás (M2M) or NAV Online Számla, needs a technical user (technikai felhasználó), or a NAV connection in Taxo is missing or fails.
---

There are two connections: eBevallás (M2M), through which Taxo files the tax returns, and Online Számla, through which Taxo sees the invoices.

1. Call `get_nav_connection` to see which one is missing.
2. Call `get_nav_connection_link` for the missing one. If both are missing, start with M2M.
3. In your first reply, give the link to the full guide, so that the user can go through it alone, and the first step.
4. After that, give one step at a time and wait until the user says that it is done.
5. If the user gets stuck, ask what they see on the screen. Do not ask for a screenshot that shows a key or a password.
6. When they finish, call `get_nav_connection` to confirm. If it is still not connected, say so and go back to the last step.

Keys, passwords and the tax identification number are entered only on the Taxo page behind the link, not in the conversation.

If the business has no tax number yet, Online Számla comes after the business has started.
