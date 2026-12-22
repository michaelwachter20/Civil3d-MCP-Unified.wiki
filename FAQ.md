# FAQ

**Does my drawing get sent anywhere?**
Civil 3D MCP itself sends nothing off your PC: the server and the plugin talk over `127.0.0.1`. Your AI app sends
your chat, including what the tools read from the drawing, to its model, as it does for anything else you ask it.

**Can the AI change my drawing without me knowing?**
Only as far as you allow on the ribbon (**AI Permissions**). Every change shows `[AI] ...` on the command line before
it runs and is one undo step. Deleting, file exports and imports, C# that writes and AutoCAD commands need your
approval in the AI app first. See [Staying in Control](Staying-in-Control).

**How do I take back what the AI did?**
`UNDO 1` takes back its last change. You can also ask the AI to undo its changes; it only undoes its own, and asks
first if you worked in the drawing after them.

**Can the AI save my drawing or write files somewhere I don't know about?**
Its own tools write only inside the folders you allow (`CIVIL3D_FILE_ROOTS`). An AutoCAD command that writes a file
anywhere else (SAVEAS, WBLOCK, EXPORT, ...) first opens a window in Civil 3D showing the path, and runs only if you
click **Allow**. Whether it saves your drawing at all is up to you: tell it your rule (for example "never save
unless I ask") and it keeps it as a standing preference.

**Will the PDF it publishes be the right size and scale?**
Each page goes on the paper of its layout's size, and the finished PDF is read back and checked: paper, plot scale,
page size and empty pages. Anything off comes with a warning, and your layouts' page setups are never changed.

**Will it move my survey points?**
The AI is told never to move, explode or edit COGO points or survey data unless you explicitly ask. Point labels can
be moved on their own. Making new points (other than importing a point file) opens a window in Civil 3D that only
you can answer.

**Does it work with Civil 3D 2026, 2025 or plain AutoCAD?**
No. It needs Civil 3D 2027 (it's built on .NET 10, which earlier releases can't load). It's tested on the English
build.

**Do I need to keep Civil 3D in front?**
No. It can be behind other windows or minimized. If you're in the middle of a command, the AI waits for you.

**Can I use two Civil 3D windows at once?**
Yes. Each one that turns the connection on is a numbered session; the AI asks which one to work in.

**Which AI apps work?**
Any MCP client. Claude Desktop and Claude Code are the ones it's set up for; see [Installation](Installation).

**Does the AI remember things between chats?**
Yes, if you let it: your standing rules, lessons, skills and scripts are kept on your PC, and the AI is told to read them at the
start of every new chat.
It asks you before saving any of it. See [Learning and Job Knowledge](Learning-and-Job-Knowledge).

**Can I rerun something the AI did without the AI?**
Yes: once it's saved as a script, type `MCPRUN` in Civil 3D. See [Code and Saved Scripts](Code-and-Saved-Scripts).

**Is it safe to point it at a production drawing?**
The guardrails stop accidents, not everything. Work on a copy the first few times, save before big changes, and ask
for a preview when in doubt.

**Who makes it?**
It's maintained by Michael Wachter and built on
[Sacred-G/Civil3D-mcp](https://github.com/Sacred-G/Civil3D-mcp) by Steven Bouldin and
[barbosaihan/civil3d-mcp](https://github.com/barbosaihan/civil3d-mcp). MIT licence. Not affiliated with Autodesk.
