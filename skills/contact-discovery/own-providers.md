# Own subscriptions (Apollo, Hunter, Proxycurl, Whitepages, …)

Read this when a step runs on the user's own provider keys (see "Choosing a source" in SKILL.md). The rest of the workflow is in SKILL.md and applies to every source: what gets written, scoring, field mapping, and the lookup limit.

**SKILL.md's rules override anything older below.** For example, the example's "keep only deliverable or accept_all" is replaced by SKILL.md's "What gets written" table, which also keeps Hunter `valid` (confirmed) and `unknown` (unconfirmed). Phones are per person: Apollo's number if the row has one, then Whitepages.

## Required environment variables

| Variable | Source | Purpose |
|---|---|---|
| `CLAUDE_PLUGIN_OPTION_api_token` or `SENDMAXX_API_TOKEN` | SendMaxx plugin / legacy env | Required for any SendMaxx call |
| `CLAUDE_PLUGIN_OPTION_base_url` or `SENDMAXX_BASE_URL` | SendMaxx plugin / legacy env | The user's SendMaxx URL |
| `APOLLO_API_KEY` | Apollo.io | Primary contact search and enrichment |
| `HUNTER_API_KEY` | Hunter.io | Email verification and finding |
| `PROXYCURL_API_KEY` | Nubela | LinkedIn profile data |
| `WHITEPAGES_API_KEY` | Whitepages Pro | Phone verification and reverse lookup |
| `OPENCORPORATES_API_KEY` | OpenCorporates | Company registration (B2G/compliance) |
| `CRUNCHBASE_API_KEY` | Crunchbase | Funding stage, investors |

SendMaxx credentials are set automatically when the plugin is enabled. For external data services, source any local env file the user keeps:

```bash
[ -f ~/.sendmaxx/env ] && source ~/.sendmaxx/env
```

If a key isn't set, skip that source and note its absence in the confidence reasoning. Never fail the whole workflow because one source is missing.

### First run: setting up keys

If the user hasn't configured a key you need, walk them through getting it without making them feel stupid:

1. **Tell them what it does in plain English.** "Apollo is where I'll search for the actual people. You'll need a paid Apollo account."
2. **Send them to the right page** — see the URLs in the table below.
3. **Ask them to paste the key** when they have it.
4. **Save it** to `~/.sendmaxx/env` so future sessions have it. Don't make them paste it again.

```bash
# Append a key to ~/.sendmaxx/env
echo 'export APOLLO_API_KEY="..."' >> ~/.sendmaxx/env
chmod 600 ~/.sendmaxx/env
```

Then tell them to either run `source ~/.sendmaxx/env` in this terminal or restart their shell.

### Where to get each key

| Service | Sign-up / API page |
|---|---|
| Apollo | https://app.apollo.io/#/settings/integrations/api |
| Hunter | https://hunter.io/api |
| Proxycurl | https://nubela.co/proxycurl |
| Whitepages | https://pro.whitepages.com/developer/ |
| OpenCorporates | https://opencorporates.com/api_accounts/new |
| Crunchbase | https://www.crunchbase.com/home |

Most have free tiers. Apollo and Hunter are usually enough to start.

## Calls

Per-provider calls for each step. Phone lookups now run by default (see SKILL.md), not only when dialing.

2. **Search Apollo** — `POST https://api.apollo.io/v1/mixed_people/search` with criteria (titles, industries, headcount, location)
3. **Enrich each result**:
   - Hunter for email verification (`api.hunter.io/v2/email-verifier`)
   - Proxycurl for LinkedIn current title (`nubela.co/proxycurl/api/v2/linkedin`)
   - Whitepages for phone (by default now; see SKILL.md)

## Example

User says: "Find 30 founders of seed-stage SaaS companies in California."

```
1. Apollo search: titles=["Founder","CEO","Co-founder"],
   industries=["Software"], company_size=["1-50"],
   funding_stages=["Seed"], location="California"
   → 30 candidates

2. For each:
   - Hunter verify email → keep only "deliverable" or "accept_all"
   - Proxycurl LinkedIn → confirm title is current
   - Compute confidence

3. Write rows.json (array of contact objects with the canonical fields), then:
   sendmaxx contacts import --file rows.json --format json
   → { imported: 28, skipped: 2, errors: [] }

4. sendmaxx lists create --name "CA Seed SaaS Founders" --type manual
   → captures new list ID

5. sendmaxx lists add <listId> --contacts ct_1,ct_2,...
   → all added
```

Report back with: count imported, count skipped (duplicates), confidence tier breakdown, any sources that errored.
