# Learning and Job Knowledge

The assistant keeps what it learns on your PC, so it gets better with use. Knowledge comes in **three kinds**, each
in its own place, and the assistant **asks you before saving, changing or removing any of it**.

Everything lives in the suite's shared folder: `Documents\Project Knowledge` by default (or `PROJECT_KNOWLEDGE_DIR`).
Keep it on a local disk.

## 1. How to drive Civil 3D (true on every job)

| What | Example | Where | Tool |
|---|---|---|---|
| **Preferences**: your standing rules | "we plot at 1\" = 30'" | `civil3d\preferences.json` | `civil3d_preferences` |
| **Lessons**: short, non-obvious facts about the Civil 3D API | "rebuild the surface before reading its statistics" | `civil3d\memory\lessons.jsonl` | `civil3d_memory` |
| **Skills**: how to do a task (when, rules, pitfalls, the script) | "place point labels so they don't overlap" | `civil3d\skills\` | `civil3d_skills` |
| **Saved scripts** | | `civil3d\scripts\` | `civil3d_script`, `MCPRUN` |

- **Every new chat starts informed:** your preferences, the good practices and the list of your skills go to the AI
  with the `working_safely_in_civil3d` skill, which it is told to read first.
- **This know-how stays general.** A preference, lesson, skill or script is refused when it names a job, a drawing
  file, a network path or a folder in your profile. The check finds names and paths, not meaning, so read what the
  assistant wants to save before you say yes.
- **Lessons find themselves:** lessons whose topics appear in code the AI runs come back with the result.
- **Add, never delete:** improving a skill or re-saving a script archives the previous version; removing a note,
  lesson or practice retires it. Everything except the project databases is plain text you can open and edit.

## 2. This job

| What | Where | Tool |
|---|---|---|
| **Project knowledge**: what Project Analyzer read from the job folder, plus notes the tools add | `projects\<job>.db` | `civil3d_project_notes` |
| **User Knowledge**: your own documents for the job (guidelines, client standards, code books) | `projects\<job>\User Knowledge\` | `civil3d_project_notes action=files / read` |
| **Job Lessons**: how this job does things, one Markdown document per topic | `projects\<job>\Job Lessons\` | `civil3d_project_notes action=lessons / lesson_read / lesson_write` |

- The job is matched to the drawing by its folder. When it's a known job, the AI gets a short overview at the start.
- The AI can **search** every file Project Analyzer read for words and codes such as `MH-3`, `12+50`, `C-104` or
  `RFI 12`, and look up a person, structure, sheet or RFI with its files and history.
- **Copied job folders:** when a path written in a drawing (an xref, an image) doesn't exist on your PC, the AI finds
  where that file is in your copy of the job.
- **User Knowledge** is yours: the folder is created empty the first time a tool opens the job, and nothing in it is
  ever changed. The AI reads text, Word, Excel and PowerPoint itself (PDFs and scans need Project Analyzer). It
  follows a document that applies and names it, and tells you when one conflicts with the drawings instead of
  choosing.
- The job database is **reference only**: the AI opens it read-only to read and writes only its own notes.

## 3. Every job: good practices

Engineering and company practice that holds on every job ("storm pipe minimum slope is 0.5%") goes in
`practices.json` with `civil3d_practices`, shared by the whole suite.

## Works on its own, better together

Civil 3D MCP is one of three tools that can share what they know about a job. Each installs and works on its own; on
the same PC they meet in the shared folder with no setup.

| Installed | What you get |
|---|---|
| Civil 3D MCP alone | All its Civil 3D tools; project notes; good practices; User Knowledge in text, Word, Excel and PowerPoint |
| + [Project Analyzer](https://github.com/michaelwachter20/project-analyzer) | Every job and User Knowledge document searchable (PDFs and scans too), the people, timeline and checks it found, and finding files in copied job folders |
| + TBC MCP (Trimble Business Center) | Notes either tool adds are seen by the other; good practices are shared |
