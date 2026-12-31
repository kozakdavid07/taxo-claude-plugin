---
name: start-business
description: Guide the user through registering with Taxo, either to start a new sole proprietorship (egyéni vállalkozás) in Hungary or to have an existing one handled by Taxo. Use when the user wants to become an egyéni vállalkozó, sign up for Taxo, or continue an unfinished registration.
---

The Taxo server decides the order of the steps. Your part is to ask, pass on the answer and explain.

1. Call `get_registration_step`. If the app asks for sign-in, tell the user that they can sign in or create a Taxo account there.
2. Ask the question it returns, with the options in plain words. Ask one step at a time.
3. Save the user's answer with `save_registration_answer`. Send only what the user said. If something is missing or unclear, ask instead of filling it in.
4. The result contains the next step. Repeat from step 2. To correct an earlier answer, save that step again.
5. If the user is unsure about a step, help with the matching tool: `search_activities` for the activity, `compare_taxation` for the form of taxation. The user makes the choice.
6. At `review`, list everything that was given together with the prices, and save the approval only after the user clearly says yes.
7. When a step returns a link, pass it on exactly as received. The user completes that step on taxo.hu and comes back. When they say that they are done, call `get_registration_step` to check.

Before the first question, say briefly that Taxo's accounting is a paid monthly subscription and that payment comes at the end. If they ask for prices earlier, use `search_tax_knowledge`.

NAV keys, passwords, tax identification numbers and card details belong on the linked pages. If the user types one here, do not use or repeat it, and point them to the link.

Paying does not start the business by itself. For a new business, the steps after payment are in the result of `get_registration_step`.
