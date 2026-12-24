---
name: review
description: Review a pull request URL, or the current branch's pull request, with ThinkReview.
argument-hint: "[pull request URL]"
disable-model-invocation: true
allowed-tools:
  - mcp__plugin_thinkreview_thinkreview__review_url_code
  - mcp__thinkreview__review_url_code
---

# Review one pull request with ThinkReview

What the user typed after the command: $ARGUMENTS

## 1. Find the pull request

- **The user gave a pull request or merge request URL:** use it as it is.
- **No URL:** find the open pull request of the current branch.
  1. Read the branch with `git branch --show-current` and the host with `git remote get-url origin`. If `origin` does not exist, use the branch's upstream remote.
  2. Ask the host's own command-line tool, if it is installed and signed in: `gh pr view --json url,state` for GitHub, `glab mr view -F json` for GitLab, `az repos pr list --source-branch <branch> --status active` for Azure DevOps.
  3. If there is no such tool, no open pull request, or more than one, ask the user for the URL. Never guess a URL, and never create a pull request.

Say which pull request you are about to review. If you found it from the branch and the branch has commits that are not pushed, say that ThinkReview will not see them.

## 2. Review it

Call ThinkReview's `review_url_code` tool once with `prUrl`. It is `mcp__plugin_thinkreview_thinkreview__review_url_code`, or `mcp__thinkreview__review_url_code` if the user added the server before this plugin.

- Set `language` only if the user asked for one.
- Set `forceRegenerate: true` only if the user asked for a fresh review. Each new review uses review credits.
- If the server needs authentication, ask the user to run `/mcp`, choose the ThinkReview server and choose **Authenticate**.
- If the tool returns an auth, integration, or credit error, report that message and stop. Do not review the diff yourself as a substitute.

## 3. Show the result

Show ThinkReview's summary, then its findings with the most serious first, each with its file and line when it has them. Say the review is from ThinkReview. If it found nothing to fix, say so plainly.

This command only reads. Do not edit files, commit, push, or post comments. If there are findings to fix, mention that `/thinkreview:review-loop` checks them against the code and fixes them with the user's approval.
