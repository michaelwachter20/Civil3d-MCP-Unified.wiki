# Staying in Control

Several independent layers decide what the AI may do. The first two are yours, on the ribbon.

## The connection

The connection is **off** until you turn it on, per Civil 3D window, and off again every time Civil 3D starts.
Turning it on makes a random session key, kept in a session file in your Windows profile
(`%LOCALAPPDATA%\Civil3DMcpPlugin\sessions`); every request must carry it. Other Windows users can't read it.

## AI Permissions (ribbon)

Enforced inside the plugin, so no approval or client setting gets around them.

| Level | What the AI may do |
|---|---|
| **Read only** | Read. Nothing may change a drawing. |
| **Edit** | The dedicated tools may change drawings. C# that writes and raw AutoCAD commands are refused. |
| **Edit + C#** | Everything (the default). |
| **Pause** | Everything stops except the health check, until you resume. |

With Read only or Edit, C# queries and previews still run, but they can't keep anything. Pause and level changes
apply to work already queued. Your own `MCPRUN` and the ribbon are never limited.

If the AI hits a level you set, it gets `CIVIL3D.PERMISSION_DENIED` or `CIVIL3D.PAUSED` and is told not to work
around it: it says what it would do and asks you to change the setting.

## Optional password

With a password set on the ribbon, an AI must unlock the session once (you give it the password) before it can
work. Five wrong tries block unlocking for a minute. The password is stored encrypted for your Windows user. Note
that a password typed into a chat stays in that chat's history.

## Approval for risky actions

Deleting things, exporting and importing files, running C# that writes, AutoCAD commands, and other changes that
can't safely be retried need **your approval in the AI app**:

1. The AI previews the action: what would happen and whether approval is needed.
2. It asks for approval; your AI app shows you the request.
3. It retries with a single-use token.

The token is short-lived and tied to the exact tool, action, parameters, drawing and session. Changing any of them
makes it invalid.

## Previews, checks and undo

- **Preview:** a change can run as a preview that is rolled back, showing what it would add, change and erase.
- **Every change reports** what it added, changed and erased. Dedicated tools re-read what they promised; if the
  result differs, the AI must tell you.
- **Saved first / backup:** before a long or risky change the AI can refuse to run with unsaved changes, and copy
  the saved DWG to `%LOCALAPPDATA%\Civil3DMcpPlugin\backups` (the newest 5 per drawing are kept).
- **One change = one undo step.** `UNDO 1` reverts exactly the last AI change. The AI's own undo takes back only its
  own changes, and asks before undoing past work you did after them.
- **The AI's undo checks itself.** It waits for Civil 3D to finish the undo, then reports (`verified`) whether
  everything its changes added is gone and everything they erased is back. If something didn't come back, the AI
  has to tell you before going on. Steps that keep nothing (a preview, a picture of the view, a PDF publish) are
  skipped, so "undo your last change" reaches the change you meant.
- **A failed call says whether it ran:** not started, failed (rolled back), or unknown (no answer came back: check
  the drawing before anything else, never just resend).

## Points and survey data

- **Points from a file** come in only through Civil 3D's own point importer, with a Civil 3D point file format.
- **Making points any other way** first opens a window in Civil 3D that only you can answer. No answer in 50
  seconds counts as no.
- The AI is told never to move, explode or edit COGO points or other survey data unless you explicitly ask. Point
  labels can be moved on their own.

## Commands that write files

AutoCAD commands that write a file wherever their prompt is told (SAVEAS, SAVE, WBLOCK, EXPORT, DXFOUT, PLOT to a
file, ETRANSMIT and the image and data exports) first open the same kind of window in Civil 3D. It shows the command
and the path, so you see where the file would go, network drives included. "Don't allow" is the default, no answer
in 50 seconds counts as no, and nothing runs unless you click **Allow**. `QSAVE`, saving the open drawing in place,
doesn't ask. The dedicated tools (PDF publishing, LandXML, CSV and report exports, Save As) write only inside the
allowed folders (`CIVIL3D_FILE_ROOTS`).

## Guardrails in code

- C# the AI writes can't start programs, use the network, use reflection, call native code, touch the registry or
  delete files. Read-only C# can't save or write a DXF or block file.
- C# that changes an object it opened only for reading is refused before it runs: Civil 3D would apply that change
  straight to the drawing, where neither a preview nor a failed run could take it back.
- AutoCAD commands can't run SHELL, NETLOAD, AutoLISP, the external commands in `acad.pgp`, or change which code
  Civil 3D trusts and loads (SECURELOAD, TRUSTEDPATHS, APPAUTOLOAD, DEMANDLOAD and the like) or where it writes
  autosaves and its command log.
- System variables a command or script changed are reported, since undo doesn't restore them; if a command fails,
  the dialog switches (FILEDIA, CMDDIA, ...) are put back, so you aren't left without file dialogs.
- Calls known to crash Civil 3D are refused with a pointer to a safe helper.
- Scripts stop after 110 seconds (or their own limit, up to 30 minutes); a change that runs past its limit is rolled
  back, never committed late.

**These are guardrails, not a security boundary.** They stop accidents, not a determined program running under your
Windows account. Work on copies of important drawings.
