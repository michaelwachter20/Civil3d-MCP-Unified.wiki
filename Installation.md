# Installation

## What you need

- **Autodesk Civil 3D 2027** on Windows (2026 and earlier can't load the plugin).
- **An AI app** that speaks MCP: Claude Desktop, Claude Code, or another MCP client.
- **Node.js 22.15 or newer**, except when you use the Claude Desktop extension (`.mcpb`), which runs on the Node.js
  built into Claude Desktop.

No admin rights are needed.

## 1. Download

Download `civil3d-mcp-unified-<version>.zip` from the
[Releases page](https://github.com/michaelwachter20/civil3d-mcp-unified/releases) and extract **the whole zip** to a
folder, for example `Documents\civil3d-mcp`. Its `INSTALL.md` has these same steps in more detail.

## 2. Install the Civil 3D plugin

1. Close Civil 3D.
2. Double-click `Install-Civil3DPlugin.cmd`. It installs the plugin as an Autodesk bundle in
   `%APPDATA%\Autodesk\ApplicationPlugins` (no `NETLOAD` needed) and adds it to **Windows Settings → Apps**.
3. Start Civil 3D. A **Civil 3D MCP** ribbon tab appears. If Civil 3D asks whether to load it, choose
   **Always Load**.

## 3. Connect your AI app

Pick **one** of these per app.

**Claude Desktop**
- The installer offers to add the tools for you (needs Node.js 22.15+), or
- install `civil3d-mcp-<version>.mcpb` from **Settings → Extensions → Advanced settings → Install Extension** (no
  Node.js needed).

**Claude Code** (needs Node.js 22.15+). Inside your project folder:

```powershell
claude mcp add --scope project civil3d-mcp -- node "<extracted>\mcp-server\server\index.js"
```

Use `--scope user` instead to have it in every folder.

**Other MCP clients:** a stdio server with command `node` and argument `<extracted>\mcp-server\server\index.js`.

> **Connect it only once per app.** Two `civil3d-mcp` entries in one app (say the `.mcpb` extension *and* a
> `claude mcp add`) load the tools twice under one name, and an approval asked from one is then refused by the other.

## 4. Turn the AI connection on

In Civil 3D, click **AI Connection** on the **Civil 3D MCP** ribbon tab, or type `C3DMCPSTART`. It is **off every
time Civil 3D starts**, and the AI can't reach Civil 3D until you turn it on.

## 5. Try it

With a drawing open, ask your AI app:

> run civil3d_health

or

> what surfaces and alignments are in this drawing?

Next: [Getting Started](Getting-Started).

## Updating

1. Close Civil 3D and run the new zip's `Install-Civil3DPlugin.cmd`.
2. Reinstall the `.mcpb`, or point your client at the new `mcp-server` folder.
3. Restart your AI app.

**Update both parts together:** with different versions `civil3d_health` shows a warning, and requests the older plugin
doesn't know are refused. Your preferences, skills, scripts and notes are kept. What changed in each version, including any folder moves, is in the
[changelog](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/CHANGELOG.md); coming from 2.x, read
its "Upgrading from 2.x" list first.

## Uninstalling

- Close Civil 3D and run `Uninstall-Civil3DPlugin.cmd`, or remove **Civil 3D MCP plugin** in
  **Windows Settings → Apps**. It also removes the Claude Desktop entry if the installer added it.
- Remove the AI side in Claude Desktop's extension settings, or with `claude mcp remove civil3d-mcp`.
- Saved scripts, the shared knowledge folder and the log are kept; delete them by hand if you want.

## Building from source

See [For developers](https://github.com/michaelwachter20/civil3d-mcp-unified#for-developers) in the README.
