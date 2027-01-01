# The Jobs API

<img src="assets/logo.png" alt="The Jobs API" width="72">

Find jobs by role and location, then see which employers actually require a qualification. Try asking “Check three backend jobs in Berlin. Which employers require German and which only prefer it?”

## Install in Claude Code

```text
/plugin marketplace add UsamaSarwar/mcp
/plugin install thejobsapi@usamasarwar-mcp
```

Run `/mcp` and authenticate with The Jobs API. Select an active key during sign-in. Calls use your trial or paid plan allowance. Other clients that support remote HTTP and OAuth can connect to `https://thejobsapi.com/mcp/oauth`.

## Skills

- [Check job requirements](skills/check-job-requirements/SKILL.md) compares a short list against the original postings and links back to each employer.

The [setup guide](https://thejobsapi.com/docs/mcp) also offers a separate keyless demo that searches 500 US postings refreshed daily. It cannot fetch full descriptions for this skill.
