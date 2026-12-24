# ThinkReview for Claude Code

Claude Code plugin that reviews a pull request or merge request through [ThinkReview](https://thinkreview.dev). Installing the plugin is free. A review uses your ThinkReview account and review credits.

## What you get

| | |
|---|---|
| `/thinkreview:review [url]` | Reviews one pull request. Without a URL, it looks for the open pull request of the current branch. It only reads. |
| `/thinkreview:review-loop [url]` | Reviews, checks each finding against your code, fixes the real ones, and reviews again. At most 3 reviews. |
| Skill `review-pull-request` | Lets Claude call ThinkReview when you ask for a review in your own words. |
| MCP server `thinkreview` | The hosted server at `https://mcp.thinkreview.dev/v1`, with one tool: `review_url_code`. The config is URL-only. It holds no token. |

Supported hosts: GitHub and GitHub Enterprise Server, GitLab.com and self-managed GitLab, Azure DevOps Cloud and on-premise, Bitbucket Cloud and Bitbucket Data Center.

## Before you install

1. A [ThinkReview](https://thinkreview.dev) account with an active plan or available review credits.
2. Git credentials for the pull request host, saved under **Settings → Integrations** in the [ThinkReview portal](https://portal.thinkreview.dev).

## Install

In a Claude Code session:

```
/plugin marketplace add Thinkode/thinkreview-mcp
/plugin install thinkreview@thinkode
```

Or from your shell:

```bash
claude plugin marketplace add Thinkode/thinkreview-mcp
claude plugin install thinkreview@thinkode
```

If a session was already open, run `/reload-plugins` in it. Then run `/mcp`, choose the ThinkReview server, choose **Authenticate**, and finish consent in the browser.

If you already added ThinkReview with `claude mcp add`, you can keep it. Claude Code connects to the same URL only once, and the commands work with either one.

## How the loop behaves

- ThinkReview reads the pull request on your git host, so a second review only sees fixes that are pushed. The loop asks before it commits and pushes, every time.
- It asks before any fix that would change how your product behaves.
- It never comments on, approves, or merges the pull request.
- It stops after 3 reviews, because each new review uses credits.

## Update or remove

```bash
claude plugin marketplace update thinkode
claude plugin update thinkreview@thinkode
claude plugin uninstall thinkreview@thinkode
```

## Privacy and terms

- [Privacy Policy](https://thinkreview.dev/privacy-policy.html)
- [Terms of Service](https://thinkreview.dev/terms-of-service.html)
- [MCP docs](https://thinkreview.dev/docs/mcp-integration/)
- [Support](https://thinkreview.dev/contact)

This plugin is MIT licensed. The ThinkReview hosted service, APIs, and review infrastructure remain proprietary to Thinkode / ThinkReview.
