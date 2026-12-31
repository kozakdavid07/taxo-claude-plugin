# Taxo

Taxo is an online accounting service for sole proprietors in Hungary (egyéni vállalkozók). This plugin adds Taxo's tools to Claude, with skills that guide the common tasks. Ask in Hungarian or English.

## What you can do

Without an account:

- **Calculate tax:** estimate flat-rate tax (átalányadó) and the new KATA, and compare the two for your situation
- **Look things up:** tax deadlines, activity codes (ÖVTJ), step-by-step guides and facts on Hungarian sole proprietor taxation

With a Taxo account:

- **Start:** go through the Taxo registration in the conversation, as a new or existing sole proprietor
- **Connect NAV:** get step-by-step help to connect the Hungarian tax authority's systems to Taxo
- **Check your taxes:** see your tax returns, deadlines, NAV tax account balance and invoices without a payment date, and ask Taxo's staff

## Try it

- KATA vagy átalányadó éri meg jobban havi 400 000 Ft bevétellel, mellékállásban?
- Átalányadós vagyok. Milyen adóhatáridők jönnek a következő három hónapban?
- Egyéni vállalkozó szeretnék lenni. Segíts végig a regisztráción!
- Mikor jár le a következő bevallásom határideje?

## Limits

The plugin cannot file tax returns or make payments. Taxo's accounting service is a paid subscription, and you complete the payment yourself on Stripe's page.

Not tax advice. The calculations and answers are estimates and general information. Check with a tax professional before you decide, file or pay.

Nem adótanácsadás. A számítások és válaszok becslések és általános tájékoztatás. Döntés, bevallás vagy fizetés előtt kérdezz meg egy szakembert.

## Data

The plugin contains only text instructions and the address of one remote MCP server, `https://www.taxo.hu/mcp`. It runs no code on your computer.

- Calculators and searches send the details needed for the answer, such as your expected revenue or a search term. Taxo does not store them.
- Your own data is read only after you sign in to Taxo and approve the access. Registration answers are saved to your Taxo account, and a question to the staff is sent only after you approve its text.
- NAV keys, passwords, tax identification numbers and card details are not requested in the conversation. You enter them on taxo.hu or on Stripe's page.

You can withdraw access at any time at https://www.taxo.hu/connect. Privacy policy (in Hungarian): https://www.taxo.hu/legal/adatkezeles

## Support

support@taxo.hu
