# Google Ads Review by PerfoAtlas

Ask Claude to review your Google Ads account. This plugin gives Claude the PerfoAtlas audit checklist: what to look at, in which order, and how big a problem has to be before it counts.

It works for online stores, lead generation and local businesses. It only looks. It changes nothing in your account.

## Install

In Claude Code:

```
/plugin install perfoatlas-google-ads --marketplace perfoatlas/claude-plugins
```

## Two ways to use it

**With your files.** Export your campaigns, search terms or products from Google Ads, add them to the chat and ask. No account with us is needed. One file is enough to start, and Claude says which checks that file allows.

**With your account connected.** Sign in to PerfoAtlas and connect Google Ads at https://app.perfoatlas.com/audit/free. Claude then reads the numbers itself, already added up, so nothing has to be exported. Free: one Google Ads account, read only, one review a month. There is a daily maximum for all free reviews together. When it is reached, files still work.

## What you can ask

- "Review my Google Ads and tell me what to fix first."
- "Which searches waste my money?"
- "Where does my Performance Max budget go?"
- "Is my conversion tracking right?"
- "Which products only cost money?"
- "Why did my sales drop this month?"

## What is inside

| Skill | What it checks |
|---|---|
| `account-review` | The whole account, area by area, ending with at most five things to fix first |
| `tracking` | What Google counts as a sale, lead or call |
| `account-settings` | Setup, own brand name, networks, countries, what Google changes by itself |
| `budget-and-bidding` | Budgets, targets and lost showings |
| `search-terms-and-keywords` | Searches and keywords that cost money and bring nothing, and words to block |
| `ads-and-landing-pages` | Refused ads, missing ads and extensions, pages that sell badly |
| `performance-max` | Channels, asset groups, products and placements |
| `shopping-and-merchant-center` | Products, rejected products and the product feed |
| `audiences-devices-locations` | Devices, countries, hours, age groups and audiences |
| `demand-gen-and-video` | Demand Gen and YouTube ads |
| `trends` | What went up or down, and what changed that day |

## Your data

With files, nothing is sent to PerfoAtlas. With a connected account, PerfoAtlas reads your Google Ads account, keeps a copy of its numbers and sends Claude what it asks for. It never changes anything on the free plan. You can disconnect at any time in PerfoAtlas under Settings, Connected assistants.

Privacy policy: https://perfoatlas.com/privacypolicy

## Help

Questions or something wrong: https://perfoatlas.com

MIT license. PerfoAtlas is not made by or connected with Google or Anthropic.
