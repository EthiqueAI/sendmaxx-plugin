# SendMaxx Claude Plugin

Claude Code skills for Sendmaxx — the outbound sales platform where you handle conversations and Claude handles the research, writing, and follow-up.

## What's inside

| Skill | What Claude does |
|---|---|
| `sendmaxx-core` | Reads and writes your SendMaxx data (the API reference) |
| `icp-analysis` | Reads your website and builds your ideal customer profile |
| `contact-discovery` | Finds prospects with emails and phone numbers, using treg (no subscription) or your own Apollo, Hunter and LinkedIn data |
| `icp-categorization` | Scores how well each contact fits your ICP |
| `outreach-drafting` | Writes cold email campaigns with A/B subject testing |
| `call-brief` | Generates a 30-second pre-call brief from contact history |
| `personal-email` | Writes one real email to one person — standalone, reply, or a bespoke swap inside a campaign |
| `post-call` | Writes notes, classifies outcome, drafts follow-up after a call |

## Install

In Claude Code, run:

```
/plugin marketplace add EthiqueAI/sendmaxx-plugin
/plugin install sendmaxx@sendmaxx
```

You'll be prompted for your SendMaxx URL and API token. Generate the token at `<your-sendmaxx-url>/settings`.

After install, ask Claude:

> Build my ICP from `<your website URL>`

Claude will read your site, ask a few questions, and save your ICP locally as the source of truth for everything else.

## Finding contacts

Ask Claude something like "find 30 fintech compliance leaders". There are two ways it can find people, and you can use either or both:

- **treg (no subscription).** One account that reaches many data providers. You pay only for what's found, from a prepaid balance, and new accounts start with $1 free. To connect it:
  1. Type `/mcp`, choose **treg**, and click **Authenticate**.
  2. Sign in with Google, GitHub or an emailed code.
  3. Restart Claude (`/restart`).

  There's no key to copy. In the desktop app or Cowork, connect treg from the SendMaxx plugin's Connectors tab instead.
- **Your own subscriptions.** If you already pay for Apollo, Hunter, Proxycurl or Whitepages, Claude walks you through adding the keys once and uses them.

Before every search, Claude tells you what it will cost: dollars from your treg balance (roughly 5–9¢ per contact with a phone number), and lookups on your own accounts (each email check or phone lookup uses one of your credits). Claude asks first when a search goes over either limit. When you say yes, it offers to raise the limit so it doesn't keep asking for searches of that size.

### Settings

You can change these anytime. Just tell Claude (e.g. "change my budget"), or open `/plugin` → Installed → sendmaxx → Configure options.

| Setting | Default | What it does |
|---|---|---|
| Most to spend on treg finding one phone number | $0.10 | Lower finds fewer numbers; 0 turns treg phone lookups off |
| Check with me before a treg search costs more than | $1.00 | Claude shows the price and waits for your OK above this |
| Where to find contacts when you have treg and your own subscriptions | Ask me | Or "My own subscriptions first, treg for the rest", or "treg for everything" |
| If one of your own subscriptions fails or runs out during a search | Ask me | Or "Switch to treg automatically" |
| Check with me before a search uses more than this many lookups on your own subscriptions | 25 | Each email check or phone lookup on Apollo, Hunter, etc. counts as one; 0 means always ask |

## Plugin config

The plugin prompts for two values at install:

- **`base_url`** — your SendMaxx app URL (e.g. `https://app.sendmaxx.example`)
- **`api_token`** — your `sm_…` API token, stored in your OS keychain

These are exposed to skills as `$CLAUDE_PLUGIN_OPTION_base_url` and `$CLAUDE_PLUGIN_OPTION_api_token`.

Five optional settings for finding contacts have defaults, so you can skip them at install. They're listed under [Finding contacts → Settings](#settings):

- `phone_lookup_max_usd` (default `0.1`)
- `ask_before_spending_usd` (default `1`)
- `contact_data_source` (default `Ask me`)
- `when_own_provider_fails` (default `Ask me`)
- `ask_before_own_lookups` (default `25`)

## Updating

```
/plugin update sendmaxx@sendmaxx
```
