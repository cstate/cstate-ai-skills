# Connect a coding agent

Three ways, from least to most automatic. All need `CSTATE_URL` and an `agent` token. See [server-commands.md](server-commands.md).

## 1. Skills

Install the behaviour skills of this repository. The agent then knows when to ask, page or read status:

```sh
npx skills add cstate/cstate-ai-skills --skill cstate-ask-approval --skill cstate-page-oncall --skill cstate-status
```

## 2. MCP server

`cstate mcp` runs a stdio MCP server with six tools.

| Tool | Does |
| --- | --- |
| `cstate_ask_approval` | Creates an ask and waits. Returns `decision`, `note`, `answeredBy`, `askId`. Inputs: `title`, `detail`, `kind`, `wait_seconds` (default 600, maximum 3600). |
| `cstate_page_oncall` | Pages on-call. Inputs: `title`, `detail`. |
| `cstate_status` | Mode, last run, failed checks |
| `cstate_list_asks` | This token's asks. Input: `state` (`pending` or `all`). |
| `cstate_list_skills` | Server skills |
| `cstate_get_skill` | One skill with all files. Input: `slug`. |

`.mcp.json` for Claude Code (Cursor and others take the same shape in their own file):

```json
{
  "mcpServers": {
    "cstate": {
      "command": "cstate",
      "args": ["mcp"],
      "env": {
        "CSTATE_URL": "https://status-api.example.com",
        "CSTATE_TOKEN": "${CSTATE_TOKEN}"
      }
    }
  }
}
```

Keep the real token in the shell environment, not in a committed file. A missing token shows as a tool error; the server still starts.

## 3. Claude Code hook

`cstate hook claude-code` sends a permission prompt to the phone. It handles `PermissionRequest` and `PreToolUse`.

- Approved: the tool call runs.
- Denied: the call is refused and Claude reads the note.
- No answer, server unreachable or not configured: the hook prints nothing and Claude Code shows its normal prompt. It never allows a call without a human approval.

In `~/.claude/settings.json` or `.claude/settings.json`:

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "cstate hook claude-code --match '^Bash .*(git push|rm -rf|deploy|migrate)' --wait 300",
            "timeout": 330
          }
        ]
      }
    ]
  }
}
```

- `matcher` picks tools. `--match` narrows it; it is tested against `<tool name> <command, file path, URL or input JSON>`.
- `--wait` is in seconds (default 300, maximum 3600). Keep the hook `timeout` a little higher.
- Use `PreToolUse` only with a narrow `--match`: it runs before every matching call, also allowed ones.
- The phone shows the title only: the tool name and the command, cut at 200 characters. Do not approve a command you cannot see in full.
- The command, the tool input and the host name are sent to the server. Do not match tools whose input holds secrets.

Adding a hook changes the user's permission setup. Show the exact JSON and get a yes before you write it.
