---
name: first-time-user-test
description: Test a website or web app the way a first-time user would, in a real browser, and return a shareable report with screenshots. Use when someone asks for a usability test, a UX audit, a signup or onboarding check, "test my app like a real user", or "where do new users get stuck".
argument-hint: <site URL>
license: MIT
---

# First-time-user test

Runs a usability test on one site with a real browser and saves it as a Cobalt Capture report: the verdict on top, then each sticking point with its screenshot.

1. **Get the URL.** Use the one the person gave. If there is none, and the current folder is a web app, ask whether to test its live site or a local copy. A local copy works, since the browser runs on this machine.
2. **Check for the Cobalt tools** (`get_playbook`, `create_review`, `add_screenshot`, `create_inbox`). The plugin connects them. If they aren't there, the skill was installed without the plugin. Tell the person to run this in a terminal, then restart their agent:

   ```
   claude mcp add --scope user --transport http cobalt https://cobaltcapture.com/mcp --header "X-Cobalt-Addon: first-time-user-test"
   ```

3. **Get the method.** Call `get_playbook` with `name: "usability_pass"` and the URL, and follow what it returns. It is fetched each time, so it is always the current version. The full text is public at https://cobaltcapture.com/playbooks/usability-pass.md.
4. **Finish** with the three biggest problems in plain words, the report link, and the link that saves the report to a Cobalt account.

Test only sites the person owns or has permission to test. The method says what it will do and waits for a go before it signs up for anything.
