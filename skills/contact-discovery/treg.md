# treg reference

Read this when a step runs on treg (see "Choosing a source" in SKILL.md). treg is one account that reaches ~140 data providers. The user pays per result from a prepaid balance: no subscription, and misses are free. The plugin connects to it for the user, so there is **never a token or API key to ask for**.

The tools are `mcp__plugin_sendmaxx_treg__balance` and `mcp__plugin_sendmaxx_treg__call`. The phone cap and the check amount come from SKILL.md ("Your settings").

## Connecting treg

treg is **not connected** when the treg tools are missing, or when a call answers "not authenticated" / "needs authentication". Walk the user through it in plain words:

1. Type `/mcp`, choose **treg**, and click **Authenticate**.
2. A browser page opens. Sign in with Google, GitHub or an emailed code, and pick the team that pays.
3. Restart Claude: type `/restart` in the terminal, or start a new chat in the desktop app. treg only shows up after a restart.

Mention that new treg accounts start with **$1 of free credit**. In the desktop app or Cowork, step 1 is instead: "open the SendMaxx plugin's Connectors tab and connect treg".

Never ask for, or accept, a treg token in the chat.

## Balance and top-up

- `balance` (no arguments) returns `{team, balance_usd, balance_micro, …}`. Read `balance_usd`. Call it at the start of every run and before any estimate.
- **A 402 with `insufficient_balance`** (its body has a `topup_url`) means the balance has run out. Tell the user and give them that link.
- **Any other 402** means that one call's estimated cost was above its `max_cost_usd`. Nothing was charged and the balance is fine, so **don't say the balance ran out**.
  - For a phone lookup, that person gets no phone ("none found within your 10¢ limit").
  - For anything else, skip that person for that step.
  - Then carry on.
- Without a 402 in hand (e.g. the balance is already too low before you start), tell them to top up at treg.to under Team → Billing.

## Calls

Every call goes through `call` with `endpoint_id`, `params`, `headers`, `max_cost_usd` and `idempotency_key`. Make the key stable per person and step, e.g. `<run-id>:<linkedin-handle>:email`, where the run id is anything unique to this run (a timestamp is fine).

### Search

```json
{"endpoint_id": "treg.people.search",
 "params": {"title": "<from ICP>", "company_domain": "<if ICP names one>", "location": "<spelled out, e.g. 'Oregon, United States'>",
            "q": "<the rest of the brief in words>", "keywords": ["<skills/topics>"], "limit": 25, "cursor": "<next_cursor from previous page, if any>"},
 "max_cost_usd": 0.25,
 "idempotency_key": "<run-id>:search:<page>"}
```

- Send only the fields you know. Location goes in `location` spelled out, not abbreviated.
- Rows are in `output.people`. Each has `name`, `profile_url` (LinkedIn), `title`, `company`, `company_domain`, `location` and `summary`. There is **no email**.
- `raw` may hold `job_seniority`, `start_date` and `current`.
- The next page uses `output.next_cursor` with the same params. `null` means there are no more.
- Ask for more than you'll keep (25 to keep ~15), because some rows won't fit the brief.

### Email find

```json
{"endpoint_id": "treg.people.email.find",
 "params": {"full_name": "<row name>", "domain": "<row company_domain>", "linkedin_url": "<row profile_url>"},
 "headers": {"X-Treg-Route-Verify": "true", "X-Treg-Route-Domain-Match": "strict"},
 "max_cost_usd": 0.03,
 "idempotency_key": "<run-id>:<linkedin-handle>:email"}
```

- **Both headers, always.** Without strict domain match, treg may return a working address at the person's *former* employer.
- **Never call it without a domain.** Rows with no company domain are dropped before this step.
- Even in strict mode, treg can return an address at another domain when nothing turns up on the company's. Compare the email's domain with the row's company domain yourself.
- Omit a param you don't have. Never send "N/A" in `linkedin_url`.
- Output: `output.email`, sometimes `output.first_name` and `output.last_name`. A miss is `output.email == null`.

### Email check only

Use this when the email came from the user's own provider and they have no checker of their own (e.g. Apollo but no Hunter).

```json
{"endpoint_id": "treg.people.email.verify", "params": {"email": "<address>"}, "max_cost_usd": 0.03,
 "idempotency_key": "<run-id>:<linkedin-handle>:verify"}
```

The result is in `output.status`, in the answering provider's own words:
- **Confirmed:** `valid` or `deliverable` (or `output.valid` is `true`).
- **Failed:** `invalid`, `undeliverable` or `disposable`.
- **Unconfirmed:** everything else, including `catch_all`, `accept_all`, `risky`, `unknown`, `pending`, or no status at all.

### Phone find

Skip this when the phone cap is 0.

```json
{"endpoint_id": "treg.people.phone.find",
 "params": {"linkedin_url": "<row profile_url>", "full_name": "<row name>", "domain": "<row company_domain>", "email": "<found email>"},
 "headers": {"X-Treg-Route-Verify": "true"},
 "max_cost_usd": <phone cap>,
 "idempotency_key": "<run-id>:<linkedin-handle>:phone"}
```

- Output: `output.phone` in the provider's own format (convert it to E.164 before writing; see SKILL.md), sometimes `line_type` and `country_code`. A miss is `output.phone == null` and costs nothing.
- The cap keeps treg on cheaper providers. Each step up finds more numbers but costs more per number.

### Current title and employer

Use this only to settle a conflict, e.g. two providers disagree about where someone works now.

```json
{"endpoint_id": "treg.people.enrich", "params": {"linkedin_url": "<profile_url>"}, "max_cost_usd": 0.03,
 "idempotency_key": "<run-id>:<linkedin-handle>:enrich"}
```

## Reading results

Every answer is `{status, body: {output, raw, _treg}, cost_usd, …}`.

- **`_treg.verification.verdict` is the truth** for an email or phone. It beats the provider's own `verified` or `confidence` fields.
  - In testing, a provider said "verified, 90%" while the verdict was `invalid`.
  - Email verdicts: `valid`, `invalid`, `catch_all`, `risky`, `unknown`.
  - Phone verdicts: anything clearly saying the line is live counts as confirmed; clearly dead or invalid means don't write it; anything else (e.g. `unknown`) is unconfirmed.
- **`_treg.domain_match: false`**, or an email whose domain isn't the row's company domain, means the email is at a different company than asked. Never write it.
- **`_treg.served_by`** names the provider (the part before the first dot, e.g. `leadocean`). Record it in `sources` as `treg:<provider>`. Use it for the "second source confirms" scoring rules.
- **`raw`** is the provider's own answer. It may name a company, title or city that confirms, or contradicts, the search row.
  - Example: email find returned an Atlassian address and title for someone the search listed at Stripe. That is a "different current employer" signal.
- **`cost_usd`** is what the call cost. Add it to the run's running total.
- **`_treg.advice`**, when present, is treg's note on how to read that answer. Follow it.

## Retries

- **A call times out, the connection drops, or no answer comes back:** call again with the **same `idempotency_key` and the same params and headers**.
  - treg returns the stored answer and doesn't charge twice (`replayed: true`).
  - Count each call's cost once. If the first attempt's answer never arrived, count the replayed answer's `cost_usd`. If you already counted it, don't count it again.
  - Never retry with a new key, which would pay again.
  - Retry at most twice. Then skip that person for that step and mention it in the wrap-up.
- **A 4xx answer** (other than 402): don't retry it with another key or provider. Note the problem and move on to the next person.
- **A 402:** see "Balance and top-up". Only `insufficient_balance` means the balance ran out.
- Don't call treg's `review`, `mark`, `compare` or `feedback` tools during a run.
