# Troubleshooting

**Where to look first:** ask the AI to run `civil3d_health`, type `C3DMCPSTATUS` in Civil 3D, and read the plugin log
at `%LOCALAPPDATA%\Civil3DMcpPlugin\plugin.log`.

## Can't connect

**"No Civil 3D window has the AI connection on"**
- The connection is off. Click **AI Connection** on the **Civil 3D MCP** ribbon tab or type `C3DMCPSTART`. It is off
  every time Civil 3D starts.
- `C3DMCPSTATUS` shows the session number and port (8080-8089). If you set `CIVIL3D_PORT` for the server, it must
  match; it's usually better left unset.

**No Civil 3D MCP ribbon tab**
- The plugin didn't load. Close Civil 3D, run `Install-Civil3DPlugin.cmd` again, and answer **Always Load** when
  Civil 3D asks.
- Civil 3D 2026 and earlier can't load it.

**The tools show up twice, or an approval is refused right after you gave it**
- `civil3d-mcp` is connected twice in the same AI app (for example the `.mcpb` extension *and* `claude mcp add`).
  Remove one.

**`civil3d_health` shows a version warning, or a request is refused as unknown, after an update**
- Update both parts together; see [Installation](Installation#updating).

## Error codes

| Code | What it means | What to do |
|---|---|---|
| `CIVIL3D.PERMISSION_DENIED` | The AI Permissions level on the ribbon doesn't allow that. Nothing ran. | Raise the level if you want the change. |
| `CIVIL3D.PAUSED` | You paused the AI on the ribbon. Nothing ran. | Resume it there. |
| `CIVIL3D.PASSWORD_REQUIRED` | The session has a password. | Give it to the AI, or clear the password on the ribbon. |
| `CIVIL3D.SESSION_REQUIRED` | Several Civil 3D windows have the connection on. | Tell the AI which session number (on the ribbon tab) to use. |
| `CIVIL3D.HOST_BUSY` or "Request timed out" | You're inside a command, so AI requests are waiting. | Finish the command or press Esc. |
| `CIVIL3D.APPROVAL_REQUIRED` | The action needs your approval. | The AI should preview it and ask. A token stops working when the parameters, drawing or session change. |
| `CIVIL3D.USER_DECLINED` | You clicked "Don't allow" in a Civil 3D window (making points, a command that writes a file), or didn't answer within 50 seconds. Nothing ran. | If you do want it, say so in the chat; the same question isn't asked again for 30 seconds after a no. |
| `CIVIL3D.SANDBOX_VIOLATION` | The script or command does something the guardrails block. Nothing ran. | The message says what and usually how to do it safely. |

## Other messages

**"No active document"**: open a drawing first.

**"Alignment/Surface not found"**: names ignore case but must otherwise match. Ask the AI to list them.

**A tool name isn't in my AI app's list**: expected; aliases are hidden by default. Use the job-area tool with its
`action`, or set `CIVIL3D_ENABLE_TOOL_ALIASES=true` and restart the app's connection.

**An answer says it was cut**: the rest is kept; the AI reads it with `civil3d_report`.

**A call's outcome is "unknown"**: no answer came back, so the change may or may not have happened. Check the
drawing before anything else; don't just send it again. `civil3d_health` lists the last five calls that finished
after the server stopped waiting (`finishedAfterCallerLeft`), so the AI can tell whether a long change went in.

**"Not undoing: after the AI's last change came ..."**: you (or something else) worked in the drawing after the AI's
change, and undoing past that would undo it too. Use Ctrl+Z yourself, or tell the AI it may force the undo.

**An undo answer says `ok: false`**: some objects the AI added are still there, or some it erased aren't back.
Check the drawing (Ctrl+Z history, or ask the AI to look) before going on.

**A PDF came with warnings**: read them before using the PDF. They say when a sheet isn't at 1:1, went on another
paper, is cut off, came out empty, or when the page count doesn't match.

**The drawing is open read-only** (`civil3d_drawing action=info` says `readOnly`): someone else has it open, or the
file is read-only. Changes can only be kept with Save As under a new name.

**A command waits on a dialog**: some actions (Storm and Sanitary Analysis, data shortcut sync) open a Civil 3D
dialog and wait until you close it, up to 30 minutes.

## Known limits

- Civil 3D 2027 only, tested on the English build. Not plain AutoCAD.
- Civil 3D's API doesn't reach grading groups; the AI counts gradings and points you to the Grading Creation Tools.
- The view follower works in model space only; the view picture shows the active viewport.
- A script that recurses, or makes one long call into Civil 3D, can freeze Civil 3D until it returns.
- What still needs work is in the
  [roadmap](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/ROADMAP.md).

Still stuck? [Open an issue](https://github.com/michaelwachter20/civil3d-mcp-unified/issues) with your Civil 3D
build, the version of Civil 3D MCP, what you asked and the error. Leave out drawing names, job names and anything
else about your projects.
