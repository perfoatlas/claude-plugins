# Google Ads Review by PerfoAtlas

Ask Claude to review your Google Ads account. This plugin gives Claude the PerfoAtlas audit checklist: what to look at, in which order, and how big a problem has to be before it counts.

It works for online stores, lead generation and local businesses. The skills review your account and tell you what to fix first.

## Install

In Claude Code:

```
/plugin install perfoatlas-google-ads --marketplace perfoatlas/claude-plugins
```

## Two ways to use it

**With your files.** Export your campaigns, search terms or products from Google Ads, add them to the chat and ask. No account with us is needed. One file is enough to start, and Claude says which checks that file allows.

**With your account connected.** Sign in to PerfoAtlas and connect Google Ads at https://app.perfoatlas.com/audit/free. Claude then reads the numbers itself, already added up, so nothing has to be exported. Free: one Google Ads account, one review a week. There is a daily maximum for all free reviews together. When it is reached, files still work.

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

With files, the skills work on them in your chat and don't need PerfoAtlas.

With a connected account, PerfoAtlas reads your Google Ads account, and the Merchant Center its campaigns use if you allowed that. It keeps a copy of those numbers on its servers while your PerfoAtlas account exists, and sends Claude what it asks for. PerfoAtlas receives the requests Claude sends to its tools, not your whole conversation, and keeps a log of them.

You can disconnect at any time in PerfoAtlas under Settings, Connected assistants.

## What the PerfoAtlas connection can do

The plugin connects to the PerfoAtlas server. Which tools you get depends on your PerfoAtlas login.

**On the free plan**, the tools give Claude the numbers of your account. One of them, `start_first_check`, makes PerfoAtlas read your account and save a copy of its numbers.

**With a paid PerfoAtlas plan**, the same connection also has tools that write:

- In Google Ads: change budgets, bids, targets and settings, pause or turn on campaigns, ads and keywords, block searches, add or edit ads, keywords, links and audiences, create campaigns, and delete campaigns, asset groups or keywords for good.
- In Merchant Center: send product titles and details.
- In PerfoAtlas: save brand rules, margin and alert settings, mark alerts as done, save or delete drafts, and send the PerfoAtlas team a short note about something it can't do yet.

Changes in Google Ads and Merchant Center show a form first and wait for your approval. You can choose to let small Google Ads changes through without the form, one account at a time. From Claude Code, the tools that change Google Ads or Merchant Center don't work. Some AI jobs use PerfoAtlas credits; the price is shown first.

## Our own promotion

PerfoAtlas sells a paid plan. After a free review, when you reach a limit of the free plan, or when you ask for something it doesn't include, the answer can name the paid plan and give a link to it. That line is our own advertising.

Privacy policy: https://perfoatlas.com/privacypolicy

## Help

Questions or something wrong: https://perfoatlas.com

MIT license. PerfoAtlas is not made by or connected with Google or Anthropic.
