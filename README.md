# Connect Claude Code to an Ace Data Cloud Coding Plan

<!-- adc-guide-date=2026-12-20 -->

Use a plan-scoped key for one small Claude Code task before moving other clients. The goal is to verify two things separately: the CLI can reach a model over Anthropic Messages, and the request appears under the intended plan rather than spending from your general balance.

## 1. Get a plan key and choose a model

You need Bash (macOS, Linux, or WSL), Claude Code installed (`claude --version`), and an active Ace Data Cloud Coding Plan. In [Balance Management](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_api_key), open **Coding Plan → Management → Manage Keys** and create or copy a plan-specific key. A general-purpose key works with the same environment variables but bills the general balance; it is not interchangeable for this test. Choose a full model ID that supports Messages and is available to your key, using the [model catalog](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_product) as a starting point.

## 2. Run one read-only smoke test

The block prompts for the key without echoing it. The subshell keeps the exports out of your parent shell; the temporary working directory contains only a sample README. The API base URL below does not include an endpoint path. Starting the CLI is local setup; **sending the prompt can consume Credits**.

```bash
(
  workdir=$(mktemp -d) || exit 1
  cd "$workdir" || exit 1
  printf '%s\n' '# Queue demo' 'This example batches work in groups of three.' > README.md

  read -r -s -p 'Coding Plan key: ' ANTHROPIC_AUTH_TOKEN || exit 1
  printf '\n'
  test -n "$ANTHROPIC_AUTH_TOKEN" || exit 1
  export ANTHROPIC_AUTH_TOKEN
  export ANTHROPIC_BASE_URL='https://api.acedata.cloud'
  unset ANTHROPIC_API_KEY

  read -r -p 'Supported Messages model ID: ' model || exit 1
  test -n "$model" || exit 1
  claude --model "$model"
)
```

At the Claude Code prompt, enter: **Read `README.md` and summarize it in one sentence. Do not edit any files or run shell commands.** If asked, allow only the read of this sample file; do not bypass permission prompts. Exit the CLI when done.

**Expected result:** A sentence such as “This example processes work in batches of three.” Wording will vary. Check [Usage History](https://platform.acedata.cloud/console/usages?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_product) for the request at the time of your test, then check the Coding Plan balance under Balance Management. The example is a suggested live smoke test, not a recorded API response.

## 3. Troubleshoot before adding another client

| Symptom | What to check |
| --- | --- |
| `claude: command not found` | Verify the CLI is installed and on `PATH` with `claude --version`. |
| HTTP 401 | Check for a truncated or expired key, make sure `ANTHROPIC_API_KEY` is unset in the launch shell, and restart the CLI. |
| Model or parameter unsupported | Check that the exact model ID supports Anthropic Messages and is available with your credential. Do not copy a model ID from another protocol's configuration. |
| Charge appears on the general balance | Verify the key was created under Coding Plan rather than General Applications. Do not rely on switching models to change the billing source. |
| Plan expires or runs out | Check the plan status before retrying. The source describes a metered plan without automatic renewal or fallback to the general balance; confirm current terms on the [pricing page](https://platform.acedata.cloud/services/coding?tab=pricing&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_pricing). |

When the CLI and billing checks both pass, use the [Configuration Center](https://platform.acedata.cloud/documents/coding-plan-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_docs) for the next client. The source maps Claude Code to Anthropic Messages, Codex to OpenAI Responses, and Kimi Code and OpenClaw to OpenAI-compatible Chat Completions. Reuse the plan as appropriate, not the Claude-specific endpoint settings. Start with a short task in each client so you can identify the corresponding usage records before comparing longer or parallel workloads.

## Sources

- Ace Data Cloud: [One Coding Plan for Claude Code, Codex, Kimi Code and OpenClaw](https://platform.acedata.cloud/blog/coding-plan-stop-paying-for-fragmented-ai-coding-subscriptions?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_source_blog).
- Ace Data Cloud: [Claude Code CLI Setup Guide](https://platform.acedata.cloud/documents/claude-code-terminal-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=claude_coding_plan_readme_docs), used to verify the base URL, authentication variables, and model selection.
