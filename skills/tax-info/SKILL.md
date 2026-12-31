---
name: tax-info
description: Answer questions on tax deadlines, activity codes (ÖVTJ) and administration for a sole proprietor in Hungary. Use for questions such as when a tax return is due, which ÖVTJ code to choose, how to issue a first invoice, how to invoice a foreign client, or how to suspend the business.
---

Find the answer with the Taxo tools. No sign-in is needed.

| Question | Tool |
| - | - |
| What is due, and when | `get_tax_calendar` (ask whether they use átalányadó or KATA if it is not clear) |
| Which activity code fits the work | `search_activities`, with one or two Hungarian words |
| How to do something on a NAV or other official site | `search_guides` |
| Rules, limits, contributions, invoicing, Taxo's services and prices | `search_tax_knowledge`, with Hungarian keywords |

- `get_tax_calendar` is a general calendar. For the status of the user's own returns, use the `my-taxes` skill.
- If the first search finds nothing useful, try once more with a synonym or a shorter word. If that fails too, say that Taxo's knowledge base does not cover it.
- For activity codes, show the two to five closest matches with their codes, and let the user choose.
- For a guide, give the steps in order and the link from the result, unchanged.
- State only amounts and dates that the tools return. Pass on any warning in the result, for example about the 2027 change of the business register.

Reply in the user's language, briefly. The answers are general information, not tax advice.
