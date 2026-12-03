---
name: contact-discovery
description: Use this skill to find new contacts matching an ICP and enrich them with email and phone — through treg (no subscription, pay per result) or the user's own Apollo, Hunter, Proxycurl and Whitepages keys — score confidence, and write them to SendMaxx.
---

# Contact Discovery & Enrichment

Your job: turn a vague request like "find 50 fintech compliance leaders" into clean, enriched, scored contact records in SendMaxx, each with an email and, where one can be found, a phone number. Always use the SendMaxx Core skill for SendMaxx calls.

There are two ways to find contacts, and a user may have either or both:

- **treg**: one account, no subscription, pay per result from a prepaid balance (new accounts get $1 free). The plugin connects it for the user. Details: [treg.md](treg.md).
- **The user's own subscriptions**: Apollo, Hunter, Proxycurl, Whitepages, Crunchbase, OpenCorporates, with keys in `~/.sendmaxx/env`. Details: [own-providers.md](own-providers.md).

Most users aren't technical. Talk about "your treg balance", "your own subscriptions" and "check with you", never about tools, endpoints or settings files.

## Your settings

These come from the plugin's settings. If a value below is empty, isn't a valid number or choice, or still shows as `${user_config…}` text, use the fallback in brackets. Do it silently; don't mention broken settings to the user. If the user changed a setting earlier in this conversation, their new value wins.

- **Phone cap**, the most to spend on treg finding one phone number: `${user_config.phone_lookup_max_usd}` [fallback 0.10]. 0 means no treg phone lookups.
- **Check amount**, ask before a treg run whose worst case is above this: `${user_config.ask_before_spending_usd}` [fallback 1.00].
- **Source choice**, used only when the user has both treg and their own keys: `${user_config.contact_data_source}` [fallback "Ask me"].
- **If their own provider fails mid-run**: `${user_config.when_own_provider_fails}` [fallback "Ask me"].
- **Lookup limit**, ask before a run uses more than this many lookups on their own subscriptions: `${user_config.ask_before_own_lookups}` [fallback 25]. 0 means always ask.
  - A lookup is one request to their own account that can use a credit: a search page, email find, email check, phone lookup, title lookup or funding lookup.

The phone cap and the check amount limit treg spending, in dollars. The lookup limit covers the user's own subscriptions, which bill in their own credits.

## Changing a setting

When the user asks to change one ("change my budget", "phone numbers 5 cents max", "always use treg"), or answers one of the questions below:

1. Save it, sending only the changed keys, each value as a string:

   ```bash
   echo '{"phone_lookup_max_usd":"0.05"}' | claude plugin configure sendmaxx@sendmaxx --values-stdin --json
   ```

   | Key | Allowed values |
   |---|---|
   | `phone_lookup_max_usd` | a number from 0 to 1 |
   | `ask_before_spending_usd` | a number from 0 to 100 |
   | `contact_data_source` | exactly `Ask me`, `My own subscriptions first, treg for the rest`, or `treg for everything` |
   | `when_own_provider_fails` | exactly `Ask me` or `Switch to treg automatically` |
   | `ask_before_own_lookups` | a whole number from 0 to 10000 |

   Several keys can go in one call, e.g. `{"ask_before_spending_usd":"3.5","ask_before_own_lookups":"70"}`.

2. Read the output.
   - `"saved": [...]` means it worked.
   - `"refused": {"message": "..."}` means it didn't. Pass the message on in plain words, e.g. "The phone limit has to be between $0 and $1."
3. Confirm plainly, e.g. "Done. I'll spend at most 5¢ looking for each phone number." Use the new value for the rest of this conversation. The saved setting takes over the next time Claude starts.
4. If the command isn't available or fails for another reason, tell them they can change it themselves in `/plugin` → Installed → sendmaxx → Configure options. In Cowork or the desktop chat, where that isn't available, say the change applies to this conversation only.

## Choosing a source

At the start of every run, find out what the user has:

1. **Their own keys.** List which provider keys are set, without printing the keys themselves:

   ```bash
   ( [ -f ~/.sendmaxx/env ] && . ~/.sendmaxx/env; env ) | grep -oE '^(APOLLO|HUNTER|PROXYCURL|WHITEPAGES|CRUNCHBASE|OPENCORPORATES)_API_KEY=' | tr -d '='
   ```

2. **treg.** Call `mcp__plugin_sendmaxx_treg__balance`.
   - An answer means treg is connected. Note `balance_usd`.
   - A missing tool, or "not authenticated" / "needs authentication", means it isn't connected.

Then:

| What they have | What to do |
|---|---|
| Neither | Offer treg as the easy start: no subscription, $1 free. Walk them through [connecting treg](treg.md#connecting-treg). In one sentence, mention that people who already pay for Apollo or Hunter can use those instead (see [own-providers.md](own-providers.md) for key setup). |
| Only treg | Use treg for every step. Don't ask. |
| Only their own keys | Use them, as below. If their keys don't cover a step, say **once**, in one sentence, that connecting treg would fill it with no subscription. A step isn't covered when they have no email checker (no Hunter), or no phone lookup (no Whitepages; Apollo only has the numbers already in its rows). Then carry on without that step. Don't bring it up again in the run. |
| Both, source choice is "Ask me" | Ask once (below), save the answer ([Changing a setting](#changing-a-setting)), then continue. |
| Both, a choice is saved | Follow it. Don't ask. |

**The question, when both are available:**

> "You have your own [Apollo and Hunter] and a treg account. Which should I use for finding contacts?
> 1. Your own subscriptions first, and treg only for what they can't do (suggested, since it uses what you already pay for)
> 2. treg for everything"

Save option 1 as `My own subscriptions first, treg for the rest` and option 2 as `treg for everything`.

**"Your own subscriptions first, treg for the rest"** works step by step. For each step, use their provider if they have one for it; otherwise use treg.

| Step | Their providers, in order | treg instead |
|---|---|---|
| Search | Apollo | treg search |
| Email | Apollo's email from the search, then the Hunter email finder | treg email find |
| Email check | Hunter email verifier | treg email check only (or the check built into treg email find) |
| Current title / employer | Proxycurl | treg current title and employer (only to settle a conflict) |
| Phone (per person) | the number already in that person's Apollo row (no extra call), then Whitepages | treg phone find, for anyone still without a number |
| Phone check | Whitepages | none on its own: treg checks only numbers it finds itself. Don't run a treg phone find just to check a number from Apollo; leave that number unconfirmed. |
| Funding | Crunchbase | none (skip) |

**"treg for everything"** uses treg for every step it covers, even when their own keys exist. Funding uses Crunchbase if they have it, otherwise it's skipped.

## When your own provider fails

If one of their own providers errors, or runs out of credits, partway through a run and treg is connected, follow the "if their own provider fails" setting. Treat every step that provider covers as failed, e.g. Hunter running out affects both its email finder and its verifier:

- **"Ask me":**
  1. Say which provider failed and for which step.
  2. Give the treg cost of the switch: the contacts still to process, times the steps that would move to treg (0.03 for an email find or check, the phone cap for a phone find). Steps that were already on treg were approved at the start and don't count again.
  3. Ask: "Switch this step to treg? I'll remember this for next time."
  - **Yes:** save `when_own_provider_fails` as `Switch to treg automatically` ([Changing a setting](#changing-a-setting)), then switch.
  - **No:** don't save anything. Finish the run without that step (or stop, if the step is search). Ask again next time.
- **"Switch to treg automatically":**
  - First work out the treg cost of the switch (as above), and check it against the treg balance and the check amount.
  - Then switch without asking, and say so in one line with the cost, e.g. "Hunter ran out of credits, so I'm checking the last 6 emails with treg (up to $0.18)."

The treg budget rules (see the Workflow's estimate and spend steps) still apply after a switch. If the cost of the switch is above the check amount, ask first, even when the setting says to switch automatically.

If treg isn't connected, say what failed, finish without that step, and offer to set treg up for next time.

## Workflow

1. **Read the ICP.** Use `sendmaxx icps list` / `sendmaxx icps get <slug>`. If there's none, ask the user for the criteria.
2. **Choose sources** (see [Choosing a source](#choosing-a-source)). If treg is connected, you already have its `balance_usd`.
3. **Estimate, show and check.** Do this before every run, for every source it uses.
   - **treg part** (if any step runs on treg):
     - **Search pages:** `ceil(contacts ÷ 15)`, counted only if search runs on treg. You ask for 25 rows to keep about 15.
     - **Per contact:** add `0.03` if the email find or email check runs on treg, plus the **phone cap** if anyone's phone may come from treg.
     - **Worst case** = `contacts × per contact + search pages × 0.25`. Real costs are usually much lower, because misses are free and cheap providers are tried first.
     - The occasional conflict check with treg's current title and employer lookup (up to $0.03 each) isn't in the estimate; it goes in the running total.
   - **Own part** (if any step runs on their keys): count the lookups, provider by provider.
     - Apollo search pages: `ceil(contacts ÷ 15)`.
     - Hunter email finds: up to one per contact.
     - Hunter email checks: one per contact.
     - Whitepages phone lookups: one per contact.
     - Crunchbase funding lookups: one per company.
     - Proxycurl title lookups are rare and only settle conflicts; they go in the running total.
   - **Tell the user in one message:** the number of contacts, the treg worst case with the treg balance, the own lookups by provider, and the current limits. For example: "Finding 30 contacts: up to $3.00 from your treg balance ($20.00), usually much less, plus about 62 lookups on your own accounts (2 Apollo searches, 30 Hunter email finds, 30 Hunter checks). I check with you above $1.00 on treg and above 25 lookups on your own accounts. Say 'change my budget' to adjust."
   - **Then pick exactly one:**
     - **treg worst case above the treg balance:**
       - Say so.
       - Offer the **largest number of contacts whose worst case, by the same formula (search pages included), fits the balance**, or a top-up first. If they accept the smaller run, its worst case becomes the approved amount.
       - If not even one contact fits, say the balance can't cover even one contact, and point them to top up at treg.to (Team → Billing).
       - Make no paid calls until they answer.
     - **treg worst case above the check amount, or own lookups above the lookup limit:** ask **once**, covering both parts. What they say yes to becomes this run's **approved amounts** (treg dollars and own lookups).
     - **Otherwise:** say it and go ahead. The check amount and the lookup limit are the approved amounts.
   - **"Remember this."** If they said yes to a run that went over a limit, offer once in this conversation: "Want me to stop asking for runs this size? I'll raise your limit to $X (and/or N lookups)."
     - Raise only the limits that were exceeded, to this run's estimate rounded up to a multiple of $0.50 or of 10 lookups. $3.00 stays $3.00, $3.10 becomes $3.50, and 62 lookups becomes 70.
     - Make the offer in the same message where you start the run. Don't hold the run for the answer.
     - On yes, save them in one call ([Changing a setting](#changing-a-setting)).
     - On no, don't offer again in this conversation.
4. **Search** with the chosen source ([treg](treg.md#search) or [Apollo](own-providers.md#calls)). Page until you have enough rows to filter.
5. **Filter before paying for anything else:**
   - Drop rows that don't fit the ICP (title, seniority, industry, location).
   - If the request or ICP names a company or domain, drop rows whose `company_domain` is different. Providers sometimes ignore a filter.
   - Drop rows with no company domain. Without one, a work email can't be tied to the right company. Count them for the wrap-up.
   - Skip people already in SendMaxx. Search by **last name only**, because the search matches text inside a single field, and its company filter needs the exact company name:

     ```bash
     sendmaxx contacts search --query "<last name>" --include-archived
     ```

     It's a match when a returned contact's first name equals the row's (ignoring case), **and** either the companies overlap (one contains the other, ignoring case and "Inc."/"Ltd" endings), or the contact's email domain equals the row's company domain. Skip matches, with no paid lookups.
6. **Email:** use the chosen source, then its check (see [What gets written](#what-gets-written)).
   - On treg, use [email find](treg.md#email-find) with both headers.
   - With their own keys, use Apollo/Hunter, then the Hunter verifier, or [treg's email check](treg.md#email-check-only) when filling the gap.
7. **Phone (on by default):** only for people whose email will be written, so no money or credits go on numbers that would be thrown away. Per person, in order:
   - the number already in their Apollo row (no extra call);
   - Whitepages, if they have it;
   - treg [phone find](treg.md#phone-find) at the phone cap, when treg is used for phones (only treg, "treg for everything", or "own first" filling the gap), and only when the cap isn't 0;
   - otherwise no phone.
8. **Track spend:** keep two running totals.
   - **treg dollars:** each treg call's `cost_usd`, counted once (see [Retries](treg.md#retries)).
   - **Own lookups:** each request to their own providers.

   If either reaches its approved amount before the run is done, pause and ask before going on.
9. **Score** each contact ([Confidence score](#confidence-score)).
10. **Write to SendMaxx after each batch** of about 25, not once at the end, so contacts already paid for are saved even if the run stops.
    - Write the batch to `rows.json`, then run `sendmaxx contacts import --file rows.json --format json`.
    - Put the score fields and `sources` on each row. `enrichedAt` defaults to the import time.
    - A row with an invalid score is skipped and named in `errors`. Check `errors` and re-import the fixed rows.
11. **Reaching the count:** "find 30" means 30 contacts imported **with an email**.
    - Keep searching more pages until you reach it, or until the approved amount is used up.
    - If the approved amount runs out first, say how many you found and offer to continue, with a new estimate.
12. **Wrap up.** Report:
    - how many were imported, and how many were skipped as duplicates;
    - the confidence tier breakdown;
    - which sources were used, and any that failed;
    - the total treg spend, and the lookups used on their own accounts;
    - how many rows were dropped for having no company website.

    List the people with no usable email by name and LinkedIn URL, and say they weren't imported because SendMaxx needs an email. Optionally add the new contacts to a list: `sendmaxx lists add <listId> --contacts id1,id2,...` (the ICP's own list is a good default).

## What gets written

SendMaxx needs an email on every contact. People without a usable one are **not imported**.

**Email**, by the check result, whichever source ran it:

| Check result | What's written |
|---|---|
| Confirmed: `valid` or `deliverable` (treg or Hunter) | the email |
| Unconfirmed: `catch_all`, `accept_all`, `risky`, `unknown`, `pending`, no status, or any other word | the email, with "email unconfirmed (<result>)" in the reasoning |
| Failed: `invalid`, `undeliverable`, `disposable`, or no email found | **not imported**; listed in the wrap-up |
| The email's domain isn't the row's company domain, or treg says `_treg.domain_match: false` | **not imported**; listed in the wrap-up. treg can return an address at another domain when nothing turns up on the company's. |

**Phone:**

| Result | What's written |
|---|---|
| Found, and its country code matches the person's location country | the phone |
| Found, but the country differs (e.g. an Irish number for someone in Mexico) | the phone, with "probably an office line" in the reasoning |
| The check says the line is dead or invalid | no phone |
| None found, or skipped | no phone |

**Convert every phone to E.164 before writing it:** `+`, then the country code, then digits only.
- Example: "(415) 555-0100" for someone in the US becomes `+14155550100`.
- When the number has no country code, use the person's country.
- If you can't tell the country, don't write the number; say so in the reasoning.

## Confidence score

Score each contact 0–10 for **how much the data can be trusted**. Each rule counts whichever source supplied the signal. Start at 0:

| Signal | Sources that can supply it | Points |
|---|---|---|
| Email confirmed | `valid` / `deliverable` (treg or Hunter) | +4 |
| Email found at the company's domain, but unconfirmed | `catch_all`, `accept_all`, `risky`, `unknown`, `pending`, or no clear answer | +1 |
| Phone confirmed live, and its country matches the person's | treg's line check, Whitepages | +2 |
| Phone found, unconfirmed, country matches | any | +1 |
| Phone country differs from the person's | any | 0 (say so in the reasoning) |
| LinkedIn profile URL present | treg search, Apollo, Proxycurl | +1 |
| A second source confirms the company | any two providers | +1 |
| A second source confirms the title | any two providers | +1 |
| Location consistent across two sources | any two providers | +1 |
| Recent funding event | Crunchbase | +2 |
| Any source reports a different current employer | any | −3 |
| Bounce history in SendMaxx | SendMaxx | −2 |
| Reassigned-number flag | Whitepages | −3 |

- **Clamp** the total to 0–10.
- **Tier:** 7+ `high`, 4–6 `medium`, 0–3 `low`. Always send both `confidenceScore` and `confidenceTier`.
- **Different sources** means different providers.
  - For treg, the provider is `_treg.served_by` up to the first dot, e.g. `leadocean`.
  - The same provider answering twice counts as one source.
  - treg's `hunter` and the user's own Hunter count as one.
  - A second source "confirms" when its `raw` answer names the same company (or domain), title or city as the first.
- **`confidenceReasoning`:** the user reads it next to the score. Write one or two plain sentences saying what was confirmed and what wasn't. Example: "Email confirmed. Phone found but probably an office line (Irish number, person in Mexico). LinkedIn and company confirmed by two providers."
- "Name matches across sources" no longer scores a point. Names almost always match, so it only inflated scores.

## Field mapping

| SendMaxx field | From (first available) |
|---|---|
| `firstName`, `lastName` | LinkedIn (Proxycurl) > treg email find `first_name` / `last_name` > Apollo > the treg search `name`, split |
| `title`, `company` | LinkedIn (Proxycurl) > Apollo > the treg search row |
| `email` | per [What gets written](#what-gets-written) |
| `phone` | per [What gets written](#what-gets-written) |
| `state`, `county` | Whitepages > Apollo > the treg `location`, parsed (best effort) |
| `sources` | every provider that supplied data, plus the LinkedIn profile URL |
| `confidenceScore`, `confidenceTier`, `confidenceReasoning` | per [Confidence score](#confidence-score) |

**`sources`** is a JSON array of provider names: `apollo`, `hunter`, `proxycurl`, `whitepages`, `crunchbase`, or `treg:<provider>` for treg. Add the URL of any page you used, such as the LinkedIn profile. The web app shows URLs as links, so the user can check your work.

```json
"sources": ["treg:leadocean", "treg:filtrat-finder", "treg:millionphones", "https://www.linkedin.com/in/ada-lovelace"]
```

## Re-enrichment

When asked to re-enrich stale contacts:

1. `sendmaxx stale --days 90` lists the contacts due for a refresh.
2. `sendmaxx contacts get <id>` shows what's already there.
3. Run the same steps, with the same [source choice](#choosing-a-source), estimate, caps and headers.
   - Only look up what's missing: a phone lookup for contacts with no phone, and the current title and employer lookup (treg, or Proxycurl) only for contacts whose title or company is empty.
   - The estimate counts just those: per contact, the phone cap and/or 0.03 on treg, or one lookup each on their own accounts. There's no search.
   - If the title and employer lookup shows a different employer than SendMaxx has on file, don't write it. List those people in the wrap-up as "may have changed jobs", and offer to update them.
4. **Never overwrite non-empty fields without the user's explicit permission.** Manual edits are sacred. Only fill empty fields, plus `enrichedAt` and `sources`. Add new sources to the existing `sources` list; don't replace it.
5. **Never overwrite an existing score.**
   - A stored score may be ICP fit rather than data confidence, and smart lists filter on it, so changing it can quietly change who a campaign goes to.
   - Write `confidenceScore`, `confidenceTier` and `confidenceReasoning` only when they're empty.
   - Tell the user how many contacts kept their existing score, and offer to re-score them if they want.
6. Apply the changes with `sendmaxx contacts update <id> --json '{...}'`. There's no bulk update: `contacts import` only inserts, never overwrites.

## Deduplication

- **Before paying,** skip people already in SendMaxx (Workflow step 5).
- **At import,** `sendmaxx contacts import` also dedups by email. Existing contacts with that email are **skipped, not overwritten**, and the response includes `skipped` and `errors`.
- **To update an existing contact,** use `sendmaxx contacts update <id>`.
