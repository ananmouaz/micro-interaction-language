# What top apps do (research notes)

Collected from Mobbin iOS screens and flows (December 2026). Mobbin shows still frames: the **states** below are observed, the **timings** are not. Use these to justify choices and to map "an app I admire" to a personality.

## Patterns that recur in polished apps

| Pattern | Observed in | What they do |
|---|---|---|
| Status, not "done" | Revolut, Wise, Klook | Revolut: "Transfer in progress · 1/3" with a dotted active step and estimates. Wise: timestamped steps ending "Your transfer's complete" plus "Repeat this transfer". Klook separates "Payment successful" from "Confirming booking". |
| Review before commit | Revolut | "Review transfer": recipient, fees, total, arrival estimate grouped in cards, a trust warning, one full-width "Send" in a fixed position. |
| Live feedback while typing | Revolut, Wise, TikTok, Snapchat | Revolut shows the detected bank under the SWIFT field. Wise recalculates the received amount live and explains the disabled button ("Enter either amount to continue"). TikTok ticks password rules one by one. |
| Layout-shaped skeletons | Swiggy, Citi Bike, Shop, Waymo, Google | Grey blocks match the final layout (avatars, text lines, tiles). Google adds a soft shimmer. |
| Undo instead of asking | X, Slack | X: "Notifications muted for this conversation · Undo" top toast. Slack: brief centered "Removed from Later" HUD. |
| Confirm only when irreversible | Reddit, Copilot, Monzo, BitePal | Reddit: "Delete post? Once you delete this post, it can't be restored" with "Go Back" / red "Yes, Delete". Copilot: "Keep goal" / red "Delete". BitePal: "Keep editing". |
| Restrained success in finance | Starling, Cash App | Starling: tinted check circle, "Done", "Payment successful." Cash App: green check, left-aligned title, one "Next". |
| Loud success in consumer | Fresha, Zip | Fresha: full-bleed gradient "Payment successful". Zip: colored banner plus deals. |
| Hidden sensitive data | Monzo | Card number and CVC masked behind "Reveal"; "Freeze card" and "Reveal PIN" as one-tap tiles under the card. |
| Big numeric input | Revolut, Wise | Amount is the largest element on screen, with a live currency/fee/arrival line beneath. |

## Anti-patterns seen

| Anti-pattern | Example | Better |
|---|---|---|
| Vague form error | OpenTable: "Please correct the highlighted field." | Wealthfront: a message per field ("Postal codes should be in the format XXXXX or XXXXX-XXXX"). |
| Mixed loaders | Perplexity: skeleton plus spinner on one screen | One loader type per screen. |
| Confirm for reversible actions | Atoms: "Undo logged habit?" sheet | Just undo, show a toast. |

## Map "an app I admire" to a personality

| App | Personality |
|---|---|
| Revolut, Wise, Monzo, Starling, Stripe, Linear, Mercury, Ramp | Precise |
| Headspace, Calm, Things, Apple Health, Oura | Calm |
| Airbnb, Uber Eats, Shop, Slack, Notion, Cash App | Friendly |
| Duolingo, Snapchat, Strava challenges, Robinhood confetti era | Expressive |

## Links

- Revolut sending money: https://mobbin.com/flows/c4a1fcdc-9763-40cb-8470-3ca850e88da2
- Revolut sending money (bank account): https://mobbin.com/flows/bd6a93e9-def6-4315-b58e-b24d337e5d41
- Wise send money: https://mobbin.com/flows/fa543ea2-2ac9-4172-ba87-239731b53716
- Monzo card screen: https://mobbin.com/screens/cd94cb0a-da6f-4399-96ca-92f52feeacd2
- Starling success: https://mobbin.com/screens/e217cef6-f238-438b-af3c-f2547ef55fb4
- Cash App success: https://mobbin.com/screens/e72c939a-8ea6-43b8-bcc2-abef1e0af3aa
- Klook payment status: https://mobbin.com/screens/efb6314b-2b0d-4371-998b-c78612e5db40
- Swiggy skeleton: https://mobbin.com/screens/157d2a19-df5e-4eb7-9cf4-0e134d591baa
- X undo toast: https://mobbin.com/screens/ed4a0353-637c-44de-89b8-4b7f681ac94d
- Slack HUD: https://mobbin.com/screens/1fccf734-9f0a-4130-8253-b3878a9d22f3
- Copilot delete confirm: https://mobbin.com/screens/36e05f50-e9c1-4441-b367-fe6509204005
- Wealthfront validation: https://mobbin.com/screens/0ae32a6c-4925-4e04-9e01-37d0de7d1480
- OpenTable validation: https://mobbin.com/screens/a8335435-a55c-4b94-821d-c088bdbab61b
- TikTok password rules: https://mobbin.com/screens/d3aef37c-cebf-400b-bc9c-04db18d5ecd6

If the Mobbin MCP server is available in the session, you may run fresh searches for the user's own category (e.g. "fitness app workout complete") to cite current examples.
