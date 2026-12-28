# First-time-user test for Claude Code

Your coding agent opens your site in a real browser, signs up as someone who has never seen it, tries real tasks, and screenshots every place it gets stuck. You get a report with the verdict on top and a link you can share.

## Install

In Claude Code:

```
/plugin marketplace add middlefieldgs/first-time-user-test
/plugin install first-time-user-test@cobalt-capture
```

Restart Claude Code, then ask:

> Run a first-time-user test of https://your-site.com

You don't need an account to run it. Your agent needs a browser it can drive, such as Playwright, and will set that up if it's missing.

## What happens

1. The agent looks at your signup page and tells you what it will do and whether it needs anything from you. It waits for you to say go.
2. It signs up with a throwaway inbox, so confirmation emails arrive and the test keeps moving.
3. It tries the tasks a new customer would try, on desktop and phone sizes, and screenshots each sticking point.
4. It writes the report: what blocked people, what slowed them down, and what was only cosmetic. If it's running in your code, it points to the file and line it thinks is the cause.

## What it can't do

- Get past a human check (a CAPTCHA) or sign in with Google. It says so before it starts, and you can hand it a signed-in session instead.
- Type a signup password. It stops so you can do that part.
- Stand in for real people. It finds the obvious sticking points before you spend a real tester's time on them.

Test only sites you own or have permission to test. It makes a real test account and test data on your site, and lists what it made at the end.

## Where the report lives, and what it costs

This add-on is open source and free. Reports are stored by [Cobalt Capture](https://cobaltcapture.com), which makes this add-on. Anyone with a report's link can open it, so treat the link like a shared document.

- Without an account, a report stays up for 30 days.
- Save it to an account and the shared link keeps working for good. Cobalt is free to try: you can edit and export a report for 7 days. Pro ($5 a month or $50 a year) keeps editing and exports open after that.

## What's in this repo

- `skills/first-time-user-test/SKILL.md`: the short instructions your agent reads.
- `.mcp.json`: connects your agent to Cobalt's server, `https://cobaltcapture.com/mcp`. It sends this add-on's name with each request so we can count how many reports come from it.

The test method itself is fetched from Cobalt each time you run it, so you always get the current one. [Read the whole thing here](https://cobaltcapture.com/playbooks/usability-pass.md).

Cobalt receives the screenshots, notes and site address your agent puts in the report, and any mail sent to the throwaway inbox. It doesn't receive your code or your conversation, unless your agent quotes some in a note. See the [privacy page](https://cobaltcapture.com/privacy).

## Other agents

The method works in any agent that can connect to an MCP server and drive a browser, such as Codex or Cursor. Add `https://cobaltcapture.com/mcp` as a server and ask for a first-time-user test.

## Questions

[Contact us](https://cobaltcapture.com/contact). A person reads every message.
