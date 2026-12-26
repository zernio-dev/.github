<div align="center">

<a href="https://zernio.com/?ref=github-org-readme">
  <img src="https://raw.githubusercontent.com/zernio-dev/.github/main/profile/banner.webp" alt="Zernio: marketing infrastructure for agents" width="100%">
</a>

### Marketing infrastructure for agents.

Posting, DMs and comments inbox, ads, analytics, SMS/WhatsApp/calls and conversions, through one API and MCP.<br>
**11 social platforms**, **7 messaging channels** and **12 ad networks** behind one key.<br>
The API is closed. Everything we build on top of it is open, and it is all here.

[Docs](https://docs.zernio.com/?ref=github-org-readme) •
[OpenAPI v2](https://zernio.com/openapi-v2.json) •
[MCP server](https://docs.zernio.com/mcp?ref=github-org-readme) •
[Get an API key](https://zernio.com/signup?ref=github-org-readme) •
[Status](https://status.zernio.com)

</div>

## List connected accounts with API v2

[Set your API key](#start) first. Install the package below, save the Node.js example as `accounts.mjs`, and run `node accounts.mjs`. If you haven't connected any accounts yet, the list will be empty.

Using API v1? See the [v1 examples and endpoint table](https://github.com/zernio-dev/.github/blob/ff646c863395c005053e755359f101d479df831f/profile/README.md) and [v1 spec](https://zernio.com/openapi.yaml).

```bash
npm install @zernio/node
```

```typescript
import { Zernio } from '@zernio/node';

const zernio = new Zernio(); // reads ZERNIO_API_KEY

const page = await zernio.v2.accounts.listAccounts({ query: { limit: 20 } });
for (const account of page.data) console.log(account.platform, account.id);
```

[![@zernio/node](https://img.shields.io/npm/v/%40zernio%2Fnode?label=%40zernio%2Fnode&color=EB3514)](https://www.npmjs.com/package/@zernio/node)
[![zernio-sdk](https://img.shields.io/pypi/v/zernio-sdk?label=zernio-sdk&color=EB3514)](https://pypi.org/project/zernio-sdk/)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-EB3514)](https://zernio.com/openapi-v2.json)
[![Docs](https://img.shields.io/badge/docs-zernio.com-555)](https://docs.zernio.com/?ref=github-org-readme)

## Save a draft with curl

First, list your connected accounts.

```bash
curl https://api.zernio.com/v2/accounts \
  -H "Authorization: Bearer $ZERNIO_API_KEY"
```

In `data`, find an X account with `platform` set to `twitter` and `status` set to `connected`. Set `ACCOUNT_ID` to its `id`. Set `IDEMPOTENCY_KEY` to a fresh UUID for each draft and reuse it on retries.

This command saves a draft without publishing it.

```bash
curl https://api.zernio.com/v2/posts \
  -H "Authorization: Bearer $ZERNIO_API_KEY" \
  -H "Idempotency-Key: $IDEMPOTENCY_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"content\":\"Hello from Zernio\",\"platforms\":[{\"platform\":\"twitter\",\"accountId\":\"$ACCOUNT_ID\"}],\"isDraft\":true}"
```

## Platforms

Use these `platform` values in the `platforms` array when creating a post. Each destination needs its own `accountId`.

| Platform | `platform` value |
|---|---|
| [Twitter / X](https://docs.zernio.com/platforms/twitter?ref=github-org-readme) | `twitter` |
| [Instagram](https://docs.zernio.com/platforms/instagram?ref=github-org-readme) | `instagram` |
| [Facebook](https://docs.zernio.com/platforms/facebook?ref=github-org-readme) | `facebook` |
| [LinkedIn](https://docs.zernio.com/platforms/linkedin?ref=github-org-readme) | `linkedin` |
| [TikTok](https://docs.zernio.com/platforms/tiktok?ref=github-org-readme) | `tiktok` |
| [YouTube](https://docs.zernio.com/platforms/youtube?ref=github-org-readme) | `youtube` |
| [WhatsApp](https://docs.zernio.com/platforms/whatsapp?ref=github-org-readme) | `whatsapp` |
| [Pinterest](https://docs.zernio.com/platforms/pinterest?ref=github-org-readme) | `pinterest` |
| [Reddit](https://docs.zernio.com/platforms/reddit?ref=github-org-readme) | `reddit` |
| [Bluesky](https://docs.zernio.com/platforms/bluesky?ref=github-org-readme) | `bluesky` |
| [Threads](https://docs.zernio.com/platforms/threads?ref=github-org-readme) | `threads` |
| [Google Business](https://docs.zernio.com/platforms/google-business?ref=github-org-readme) | `googlebusiness` |
| [Telegram](https://docs.zernio.com/platforms/telegram?ref=github-org-readme) | `telegram` |
| [Snapchat](https://docs.zernio.com/platforms/snapchat?ref=github-org-readme) | `snapchat` |
| [Discord](https://docs.zernio.com/platforms/discord?ref=github-org-readme) | `discord` |
| [Slack](https://docs.zernio.com/platforms/slack?ref=github-org-readme) | `slack` |

### Ad networks (12)

To connect an ad account, use one of these `platform` values in the body of `POST /connections`.

`metaads`, `googleads`, `tiktokads`, `linkedinads`, `pinterestads`, `xads`, [`openaiads`](https://docs.zernio.com/platforms/openai-ads?ref=github-org-readme), `redditads`, `microsoftads`, `amazonads`, `tradedeskdsp`, `snapchatads`.

## What you can call

These paths are relative to `https://api.zernio.com/v2`. Send your API key as a bearer token. Check the [v2 spec](https://zernio.com/openapi-v2.json) for required fields and headers, including `Idempotency-Key` for posts, media uploads and messages.

| Area | Example operations |
|---|---|
| Publishing | `POST /posts` · `POST /media/uploads` |
| Queue | `GET /profiles/{profileId}/queues` |
| Inbox | `GET /conversations` · `POST /messages` · `GET /reviews` |
| Analytics | `GET /metrics/posts` · `GET /metrics/accounts` |
| Ads | `GET /ad-accounts` · `GET /ad-accounts/{adAccountId}/campaigns` |
| WhatsApp | `GET /channels/whatsapp/{accountId}/templates` |
| CRM | `GET /contacts` · `GET /automations?kind=sequence` |
| Integration | `POST /connections` · `GET /webhooks` · `GET /usage` |

> [!TIP]
> Building multi-tenant? Start at the [multi-tenant guide](https://docs.zernio.com/multi-tenant?ref=github-org-readme). Prefer to generate your own client? The [spec](https://zernio.com/openapi-v2.json) is public and complete.

## SDKs

For API v2, use the v2 clients in Node.js, Python, Go, Ruby, PHP or Java. The published Rust and .NET clients use v1. Use HTTP for v2 in those languages.

<!-- Curation rule: one row per officially maintained client library. Do not add a row until the
     package is published and the install command in it actually works. -->

| Language | Install | Version |
|---|---|---|
| [Node.js](https://github.com/zernio-dev/zernio-node) | `npm install @zernio/node` | [![npm](https://img.shields.io/npm/v/%40zernio%2Fnode?label=&color=EB3514)](https://www.npmjs.com/package/@zernio/node) |
| [Python](https://github.com/zernio-dev/zernio-python) | `pip install zernio-sdk` | [![PyPI](https://img.shields.io/pypi/v/zernio-sdk?label=&color=EB3514)](https://pypi.org/project/zernio-sdk/) |
| [Go](https://github.com/zernio-dev/zernio-go) | `go get github.com/zernio-dev/zernio-go` | [![Go](https://img.shields.io/github/v/tag/zernio-dev/zernio-go?label=&color=EB3514)](https://github.com/zernio-dev/zernio-go/tags) |
| [Ruby](https://github.com/zernio-dev/zernio-ruby) | `gem install zernio-sdk` | [![Gem](https://img.shields.io/gem/v/zernio-sdk?label=&color=EB3514)](https://rubygems.org/gems/zernio-sdk) |
| [PHP](https://github.com/zernio-dev/zernio-php) | `composer require zernio-dev/zernio-php` | [![Packagist](https://img.shields.io/packagist/v/zernio-dev/zernio-php?label=&color=EB3514)](https://packagist.org/packages/zernio-dev/zernio-php) |
| [Rust](https://github.com/zernio-dev/zernio-rust) | `cargo add zernio` | [![crates.io](https://img.shields.io/crates/v/zernio?label=&color=EB3514)](https://crates.io/crates/zernio) |
| [.NET](https://github.com/zernio-dev/zernio-dotnet) | `dotnet add package Zernio` | [![NuGet](https://img.shields.io/nuget/v/Zernio?label=&color=EB3514)](https://www.nuget.org/packages/Zernio) |
| [Java](https://github.com/zernio-dev/zernio-java) | see the repo README | JitPack and Maven Central |
| [CLI](https://github.com/zernio-dev/zernio-cli) | `npm install -g @zernio/cli` | [![npm](https://img.shields.io/npm/v/%40zernio%2Fcli?label=&color=EB3514)](https://www.npmjs.com/package/@zernio/cli) |

<details>
<summary><strong>Python quickstart</strong></summary>

<br>

Install the SDK with `pip install zernio-sdk` and [set your API key](#start).

```python
from zernio import Zernio

# Reads ZERNIO_API_KEY from environment (or pass explicitly)
client = Zernio()

page = client.v2.accounts.list_accounts(query={"limit": 20})
for account in page["data"]:
    print(account["platform"], account["id"])
```

</details>

## Agents, editors and workflow tools

| Repo | What it is |
|---|---|
| [zernio-claude-plugin](https://github.com/zernio-dev/zernio-claude-plugin) | Claude Code plugin bundling the hosted MCP server at `https://mcp.zernio.com/v2/mcp`. `/plugin marketplace add zernio-dev/zernio-claude-plugin`. [MCP docs](https://docs.zernio.com/mcp?ref=github-org-readme) |
| [zernio-cli](https://github.com/zernio-dev/zernio-cli) | Posts, inbox, broadcasts and automations from the terminal. JSON output by default, so it pipes into `jq` and into agents. [CLI docs](https://docs.zernio.com/cli?ref=github-org-readme) |
| [chat-sdk-adapter](https://github.com/zernio-dev/chat-sdk-adapter) | Official adapter for [Chat SDK](https://chat-sdk.dev/adapters/vendor-official/zernio), listed by the Chat SDK project. `npm install @zernio/chat-sdk-adapter` |
| [n8n-nodes-zernio](https://github.com/zernio-dev/n8n-nodes-zernio) | Community node for n8n. [![npm](https://img.shields.io/npm/v/n8n-nodes-zernio?label=&color=EB3514)](https://www.npmjs.com/package/n8n-nodes-zernio) |
| [cursor-plugin](https://github.com/zernio-dev/cursor-plugin) | Cursor integration with the legacy MCP endpoint |

## Apps built on the API

Real products, open source, deployable today. The fastest way to see what the API can carry.

| Project | Stars | What it is |
|---|---|---|
| **[madison](https://github.com/zernio-dev/madison)** | [![stars](https://img.shields.io/github/stars/zernio-dev/madison?style=flat&label=stars&color=EB3514)](https://github.com/zernio-dev/madison) | Open source AI agent for your Google and Meta ads. It watches the accounts, answers questions and prepares changes for you to approve. Use it in the cloud or self-host it. Live at [madison.sh](https://www.madison.sh) |
| **[zernflow](https://github.com/zernio-dev/zernflow)** | [![stars](https://img.shields.io/github/stars/zernio-dev/zernflow?style=flat&label=stars&color=EB3514)](https://github.com/zernio-dev/zernflow) | Open source ManyChat alternative. Visual flow builder, live chat inbox, contact CRM, broadcasts, sequences, A/B split. Live at [zernflow.com](https://zernflow.com) |
| **[latewiz](https://github.com/zernio-dev/latewiz)** | [![stars](https://img.shields.io/github/stars/zernio-dev/latewiz?style=flat&label=stars&color=EB3514)](https://github.com/zernio-dev/latewiz) | A complete scheduler UI: calendar, queue and composer. One-click deploy to Vercel or Railway. Live at [latewiz.com](https://latewiz.com) |
| **[unified-inbox](https://github.com/zernio-dev/unified-inbox)** | [![stars](https://img.shields.io/github/stars/zernio-dev/unified-inbox?style=flat&label=stars&color=EB3514)](https://github.com/zernio-dev/unified-inbox) | One inbox for WhatsApp, Instagram, Messenger, Telegram, X, Reddit and Bluesky. Stateless, no database, the key never reaches the browser |
| **[ads-dashboard](https://github.com/zernio-dev/ads-dashboard)** | [![stars](https://img.shields.io/github/stars/zernio-dev/ads-dashboard?style=flat&label=stars&color=EB3514)](https://github.com/zernio-dev/ads-dashboard) | Read-only ads reporting across Meta, Google, TikTok, LinkedIn, Pinterest, X and ChatGPT. Paste an API key, see your spend. Live at [ads-dashboard.zernio.com](https://ads-dashboard.zernio.com) |
| **[zernio-shopify](https://github.com/zernio-dev/zernio-shopify)** | [![stars](https://img.shields.io/github/stars/zernio-dev/zernio-shopify?style=flat&label=stars&color=EB3514)](https://github.com/zernio-dev/zernio-shopify) | Shopify app that turns products into scheduled posts, with templates, bulk scheduling and UTM tracking. Live at [store.zernio.com](https://store.zernio.com) |

<details>
<summary><strong>Also in this org</strong></summary>

<br>

<!-- Curation rule for future editors: the tables above are the supported set, not the org repo list
     (GitHub already renders that below this README). A repo is promoted out of this fold only when
     it is actively maintained, carries a LICENSE file, and is useful to someone integrating the API. -->

| Repo | What it is |
|---|---|
| [openapi-specs](https://github.com/zernio-dev/openapi-specs) | OpenAPI specs we maintain for the underlying platform APIs (Instagram, TikTok, LinkedIn and friends). Useful even if you never call Zernio |
| [zernio-api](https://github.com/zernio-dev/zernio-api) | Claude Code skill for the Zernio API |
| [social-media-api](https://github.com/zernio-dev/social-media-api) | Drop-in replacement for Ayrshare's `social-media-api` SDK, backed by Zernio. Source only, not published to npm yet |
| [crisp-mcp](https://github.com/zernio-dev/crisp-mcp) | MCP server for Crisp. Built for our own support stack, unrelated to the posting API, open sourced because people asked |

Anything not listed on this page is an experiment, a fork or an archive.

</details>

## Start

1. [Create an account](https://zernio.com/signup?ref=github-org-readme) and generate a key in the dashboard.
2. `export ZERNIO_API_KEY=sk_...`
3. Run either SDK example above to list accounts.

[Pricing](https://docs.zernio.com/pricing?ref=github-org-readme) ·
[Changelog](https://docs.zernio.com/changelog?ref=github-org-readme) ·
[Webhooks](https://docs.zernio.com/webhooks?ref=github-org-readme) ·
[SDK docs](https://docs.zernio.com/sdks?ref=github-org-readme) ·
[Status](https://status.zernio.com)

Bugs and feature requests go in the issue tracker of the relevant repo above.

<div align="center">

[<kbd> <br> Get an API key ➜ <br> </kbd>](https://zernio.com/signup?ref=github-org-readme)
&nbsp;&nbsp;
[<kbd> <br> Read the docs ➜ <br> </kbd>](https://docs.zernio.com/?ref=github-org-readme)

</div>
