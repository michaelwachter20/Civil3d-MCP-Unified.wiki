# Getting Started

This page assumes the plugin is installed and your AI app is connected ([Installation](Installation)).

## The Civil 3D MCP ribbon tab

| Control | What it does |
|---|---|
| **AI Connection: ON / OFF** | Turns the connection on or off for this Civil 3D window. The line under it shows a green dot and the session (**Session 1 - port 8080**) or a red dot (**Off**). **Details** shows what it is doing. |
| **AI Permissions** | Read only, Edit, Edit + C#, or Pause. See [Staying in Control](Staying-in-Control). |
| **Password (optional)** | Type a password and press Enter; the AI then has to unlock the session before it can work. |
| **About** | Version, maintainer, licence, links. |

## Commands

| Command | What it does |
|---|---|
| `C3DMCPSTART` | Turns the AI connection on for this Civil 3D window |
| `C3DMCPSTOP` | Turns it off |
| `C3DMCPSTATUS` | Shows whether it is on, its session and port, and what it is doing |
| `C3DMCPFOLLOW` | Turns "the view follows the AI's changes" on or off (on by default) |
| `C3DMCPABOUT` | Shows the About window |
| `MCPRUN` | Runs a saved script by name, prompting for its parameters (works with the connection off) |
| `MCPSCRIPTS` | Lists the saved scripts |

## A first session

1. Open a drawing (a copy, the first time).
2. Turn the connection on: **AI Connection** or `C3DMCPSTART`.
3. In your AI app, start with something read-only:
   - "What's in this drawing?"
   - "List the alignments with their lengths and station ranges."
   - "What point groups are there, and how many points in each?"
4. Then ask for a check or a calculation:
   - "Check the Main Street profile against a 35 mph design speed."
   - "Cut and fill between EG and FG inside this boundary."
5. When you're ready, ask for a change. The AI tells you what it will do; risky actions ask for your approval in the
   AI app first.

## While the AI works

- **It works on the active drawing** of that Civil 3D window. If you switch drawings while a request waits, the
  request fails rather than writing to the wrong file.
- **Civil 3D doesn't need focus.** It can be behind other windows or minimized.
- **Your commands come first.** While you're inside a command (say `LINE` waiting for a point), AI requests wait
  until you finish or press Esc. After 30 seconds they give up with `CIVIL3D.HOST_BUSY` instead of hanging.
- **You see what it does.** The command line shows `[AI] An AI assistant is working in this Civil 3D (session 1).`
  and each change's one-line description appears as `[AI] ...` before it runs.
- **One change = one undo.** `UNDO 1` takes back exactly the AI's last change.
- **The view follows the work.** After a change, model space pans to what changed. `C3DMCPFOLLOW` turns that off.
- **It can see what you see.** It can read the command line and take a picture of the current view, without
  changing anything.
- **Units.** Lengths, areas and volumes are in the drawing's units (Drawing Settings), and every answer names them.
  COGO directions are azimuths in decimal degrees clockwise from north; a positive offset is right of the alignment
  looking up-station; profile grades are in percent.

## Several Civil 3D windows

Each Civil 3D window that turns the connection on is a numbered **session** on its own port: Session 1 on 8080,
Session 2 on 8081, up to Session 10 on 8089. The number is shown on the ribbon tab.

- With one session on, the AI uses it automatically.
- With several, the AI asks you which number to work in.

## Tips

- **Say what you mean in Civil 3D words.** Names of alignments, surfaces, profiles and styles are matched without
  regard to case; a misspelled name is refused with the names the drawing has.
- **Ask for a preview first** on anything big: "show me what this would change before doing it".
- **Save before a long change**, or ask the AI to make a backup first (it can copy the saved DWG before writing).
- **Save it as a script** when a task will come up again; see [Code and Saved Scripts](Code-and-Saved-Scripts).
