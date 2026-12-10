# Configuration

Everything is optional: the defaults suit a normal setup on one PC. This page lists the settings people change most;
every setting is in the README's
[Configuration reference](https://github.com/michaelwachter20/civil3d-mcp-unified#configuration-reference).

**Where they go:**
- Settings for the **MCP server** go in your AI app's server settings (the `env` block of its MCP configuration).
- Settings for the **plugin** go in the Windows environment that starts Civil 3D: add a user environment variable,
  then restart Civil 3D.

## Plugin (Civil 3D side)

| Variable | Default | What it does |
|---|---|---|
| `CIVIL3D_MCP_AUTOSTART` | `false` | `true` turns the AI connection on when the plugin loads |
| `CIVIL3D_FILE_ROOTS` | your Documents folder | Semicolon-separated folders the plugin may read from and write to (imports, exports, PDFs). **Add your job folders here.** |
| `CIVIL3D_FOLLOW_VIEW` | `true` | `false` keeps the view where it is after changes (`C3DMCPFOLLOW` switches it while running) |
| `CIVIL3D_BACKUP_KEEP` | `5` | DWG backups kept per drawing |
| `CIVIL3D_MCP_PORT` | first free of 8080-8089 | A fixed port for this Civil 3D |
| `CIVIL3D_POINT_CREATION` | `ask` | Making COGO points other than from a file: `ask` (a window you answer), `off` (always refused), `allow` (no window; unattended tests only) |
| `CIVIL3D_FILE_WRITE_COMMANDS` | `ask` | AutoCAD commands that write files (SAVEAS, WBLOCK, EXPORT, ...): `ask`, `off` or `allow`, as above |

## MCP server (AI side)

| Variable | Default | What it does |
|---|---|---|
| `CIVIL3D_TOOL_MODE` | *(unset)* | `search` lists only the everyday tools plus a search tool, for AI apps that load every tool into every chat |
| `CIVIL3D_ENABLE_TOOL_ALIASES` | `false` | `true` lists every narrower alias tool as well |
| `CIVIL3D_PORT` | *(unset)* | Forces one port. Leave it unset: the server finds the sessions itself |
| `CIVIL3D_MAX_INLINE_KB` | `48` | Answers bigger than this are cut and kept for `civil3d_report` |
| `CIVIL3D_LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` |

## Both

| Variable | Default | What it does |
|---|---|---|
| `PROJECT_KNOWLEDGE_DIR` | `Documents\Project Knowledge` | The shared folder for preferences, skills, scripts, job notes and practices |
| `CIVIL3D_SCRIPTS_DIR` | `<shared folder>\civil3d\scripts` | Where saved scripts live; set it in both places (for example, a team folder only trusted people can write to) |
| `CIVIL3D_SCRIPT_TIMEOUT_SECONDS` | `110` | Script time limit when a call sets none |
| `CIVIL3D_IDLE_WAIT_SECONDS` | `30` | How long a request waits for your running command before giving up |

## Example: Claude Desktop server settings

```json
{
  "mcpServers": {
    "civil3d-mcp": {
      "command": "node",
      "args": ["C:\\Users\\you\\Documents\\civil3d-mcp\\mcp-server\\server\\index.js"],
      "env": { "CIVIL3D_TOOL_MODE": "search" }
    }
  }
}
```

## Example: a plugin setting (PowerShell, then restart Civil 3D)

```powershell
[Environment]::SetEnvironmentVariable("CIVIL3D_FILE_ROOTS", "C:\Users\you\Documents;D:\Jobs", "User")
```
