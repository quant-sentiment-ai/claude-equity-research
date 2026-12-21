# Flashpoint MCP Integration (Primary Channel Checks)

Connect the [Flashpoint MCP](https://docs.flashpoint.ai) (`https://api.flashpoint.ai/mcp`) to verify management claims, pricing power, and customer demand with real people or calibrated synthetic panels.

## Setup

```bash
claude mcp add --transport http flashpoint https://api.flashpoint.ai/mcp
```

Run `/mcp` in Claude Code and sign in via browser OAuth (covered by a team subscription), or authenticate programmatically with an EIP-191 wallet for pay-per-call USDC on Base (`eip155:8453`) via x402.

## Verified Tools

- `chat`: Plans a multi-step study, picks tools, runs them, and explains results
- `demographics`: Population statistics for any location (US Census and international)
- `tool_survey`: Build, edit, launch, recruit for, analyze, and export a survey
- `tool_qual`: AI-moderated interviews with discussion guide, fielding, and themed results
- `panel`: Synthetic AI persona panels (`create`, `run`, `create_and_run`) or real paid respondents (`recruit` via Prolific, Dynata, or Cint)
- `presentation`: Editable `.pptx` deck with charts
- `payment_confirmation`: Pays for a quoted real-respondent panel after explicit confirmation (wallet mode only)

## References

- Docs: https://docs.flashpoint.ai
- Authentication and wallet setup: https://docs.flashpoint.ai/authentication
- Channel Check example app: https://github.com/flashpoint-ai/channel-check
