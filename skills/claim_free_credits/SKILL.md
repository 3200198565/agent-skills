---
name: claim_free_credits
description: Find and claim free API credits, cloud trials, and free tiers, keeping eligibility-gated offers labelled, doing the legwork yourself, asking the user only for steps only they can do, and proving each credit is saved and usable before reporting it claimed.
---

# Claim free credits and free tiers in a batch

## Sort the batch before anyone signs up

- Verify each offer on the provider's own page before promising it. Note the amount, what it can pay for, the expiry, whether a card is required, and whether use stops or bills when the free amount runs out.

- Keep eligibility gated items in the list with the gate named plainly. An offer that needs an adult account, a company, a student status, or a friend's account is information for the user to decide on, not an item to silently drop or to claim with invented details.

- Never fabricate an age, address, identity, or company to pass a gate, and never use another person's account or identity without that person present and agreeing to that specific signup.

- Rank the batch by value that will actually get used before expiry. A smaller credit for a tool already in a project beats a large credit nothing will touch.

- Run independent claims in parallel when the user asks for speed, with one line per provider and no shared browser state. Merge the results yourself and keep payments and deletions out of the parallel lines.

## Do the legwork and ask once per real blocker

- Open each signup yourself and take it to the exact step that needs the user, such as a scan, a real name check, or a text message code. Do not send the user hunting through pages, popups, or a foreign language interface you could have prepared and translated first.

- Translate the one button or field the user must touch, in plain words, at the moment they must touch it. A screenshot of an English page with no pointer is work handed back, not help.

- Keep one live ask in front of the user at a time and say what happens after it. Queue the other providers behind it, because several open popups and half-finished signups at once is how codes expire and steps get lost.

- When a route blocks, such as a console refusing access or a region wall, park that item with the reason and move to the next one instead of making the user retry the same wall.

- Report once at the end unless a blocker needs the user now. One summary of claimed, parked, and gated items beats a message per item.

## Prove the storage route before creating a key

- Prove the storage route end to end before creating any key. A cloud browser clipboard may not reach the user's phone, so test the copy path with harmless text or use the secure entry flow first, while nothing valuable exists yet.

- Create the smallest number of keys that does the job. One key that calls many models beats a key per model, and every extra key is another secret to store, lose, or revoke.

- Never ask the user to paste a key into chat, and do not accept their offer to hand it over in plain text when they are frustrated. Lower the friction with a prepared secure entry instead, and say plainly where the key will live.

- Verify a claimed credit with a harmless real call inside the free amount before reporting it usable. A key that was created but never saved, or saved but never tested, is not a claimed credit.

- If a key's plain text is lost before saving, say so and plan one clean recreation through the proven route. Do not promise it was saved and verified, and do not create replacement after replacement hoping one lands.

- Turn on the provider's stop at free limit setting where it exists, and leave card binding, auto recharge, and paid upgrades off unless the user explicitly approves that spend.

## Keep an inventory the next task can spend

- Record each claimed asset in one inventory with provider, amount, what it pays for, expiry, card status, and where its credential lives without recording the credential itself.

- Check the inventory before buying compute, storage, or model calls for a new task. Spend expiring free amounts first when they fit, and tell the user which free asset a task used.

- Watch expiry dates and propose a concrete use before a large credit lapses. A credit that expires unused was never a saving.

- Re-verify balances and limits before a big run. Free tiers change, and an old screenshot is not a balance.


## Alternatives for better results

- If a claimed API will be called repeatedly, wrap it in a small helper that reads the credential from secure storage and spends only the free amount.

- Set a recurring check for new offers only at a cadence the user approved, with hard filters for card required, paid top up, and resale or shared account schemes.
