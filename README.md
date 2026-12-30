# Horizun Civil 3D MCP: an MCP server that puts an AI agent to work inside Autodesk Civil 3D

**Horizun Civil 3D MCP** is an open-source Model Context Protocol (MCP) server for **Autodesk Civil 3D**. It lets an AI agent in Claude, ChatGPT or Codex read and edit the open drawing: surfaces, alignments, profiles, corridors, pipe networks, points and sheets. Every write is a dry run first and is re-read after it is applied. Made for civil engineers and designers by Horizun Group (Miami, USA). Apache-2.0. This free edition is 0.9.7; the current edition is Horizun Civil 3D MCP Pro.

![Horizun Civil 3D MCP connects Claude, ChatGPT or Codex to the drawing open in Autodesk Civil 3D](docs/img/how-it-works.svg)

**v0.9.7** · 28 tools · Windows · Civil 3D 2024, 2025 and 2026 · Claude Desktop, Claude Code, Codex and ChatGPT · December 2026 · [Español](README.es.md)

**[Download 0.9.7](https://github.com/HorizunGroup/horizun-civil3d-mcp/releases/tag/v0.9.7)** · [Reference](docs/REFERENCE.md) · [Compatibility](docs/COMPATIBILITY.md) · [Civil 3D MCP Pro](https://horizunhub.com/en/apps/horizun-civil3d-mcp-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp)

## Which edition to use: Community 0.9.7 (free) or Pro (current)

| | Community 0.9.7 (this repository) | Horizun Civil 3D MCP Pro |
|---|---|---|
| Status, December 2026 | Available and free. Frozen: no new features or fixes | Current edition, in active development |
| Licence | Apache-2.0, source here | Included in the Horizun Pro plan |
| Civil 3D | 2024; 2025 on .NET 8 (not 2025.2.7 and later, which run .NET 10); 2026 (the .NET 10 build is a separate ZIP) | 2024, 2025, 2026 and 2027 in one package |
| Tools | 28 tools, 163 declared actions | 29 tools, 532 actions: adds corridors with assemblies, superelevation, pressure networks, sections with quantities, and styles, tables and page setups for sheets |
| Installer | Looks in Program Files, or takes `-AcadRoots` | Also finds Civil 3D installed in other folders |
| Where to get it | [Release 0.9.7](https://github.com/HorizunGroup/horizun-civil3d-mcp/releases/tag/v0.9.7) | [horizunhub.com/en/apps/horizun-civil3d-mcp-pro](https://horizunhub.com/en/apps/horizun-civil3d-mcp-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp), installed with [Horizun Suite](https://horizunhub.com/en/apps/horizun-suite/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp) |

The 0.9.7 release installs and works as documented. Issues filed here are read but no longer fixed; for support, contact Horizun through [horizunhub.com](https://horizunhub.com/en/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## What you can ask an AI agent to do in Civil 3D

- "Audit this drawing: units, coordinate system, broken references and surfaces that are out of date."
- "Compare the design surface with the existing ground and give me cut and fill volumes."
- "Create an alignment from this polyline and a profile from the existing ground surface."
- "Sample the surface elevation at these points and export the table to CSV."
- "Build a gravity pipe network from these structures and validate it."
- "Label the alignment stations and prepare the layout with its viewport."
- "Export the terrain so Revit can turn it into a Toposolid."

## Install Horizun Civil 3D MCP in three steps

Download `horizun-civil3d-mcp-0.9.7.zip` from [Releases](https://github.com/HorizunGroup/horizun-civil3d-mcp/releases/tag/v0.9.7). Nothing is compiled on your machine and you do not need the source or the .NET SDK.

1. Save your drawings and close every Civil 3D window.
2. Extract the zip and, inside the extracted folder, run:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1 -RegisterClaudeDesktop -RegisterTrustedPath
   ```

3. Restart Claude Desktop and open Civil 3D. The **Horizun Hub** ribbon tab shows the bridge status. Ask the agent to call `horizun_c3d_health`: it names the active drawing, its units and its coordinate system.

Every installed file is checked against the package (SHA-256), and a failed install rolls back. Claude Code and Codex install it as a plugin, and Claude Desktop can also use the release `.mcpb`: [plugin installation](docs/PLUGIN_INSTALL.md). ChatGPT connects through OpenAI's Secure MCP Tunnel: [ChatGPT setup](docs/CHATGPT.md).

## Compatibility: Civil 3D versions and AI clients

As of December 2026, for the Community edition 0.9.7:

| | |
|---|---|
| Operating system | Windows |
| Autodesk Civil 3D | 2024, 2025 (on .NET 8, before update 2025.2.7) and 2026. Civil 3D 2027 is supported in the Pro edition. [Details by year and update](docs/COMPATIBILITY.md) |
| AI clients | Claude Desktop, Claude Code, Codex, ChatGPT (through OpenAI's Secure MCP Tunnel) and other MCP clients over stdio |
| Units and permissions | Every answer states the drawing's units. Profiles: `read_only`, `safe_write` (default), `full_write`, `unsafe_code` |

## What the 28 tools cover

| Area | What the agent can do |
|---|---|
| Drawing | Health, audit, object census, queries over 15 Civil 3D object types, styles |
| Surfaces | Reads, sampling, volumes, design comparison, edits, elevation and slope analysis, geometric grading, feature lines |
| Road design | Alignments, profiles and profile views, sample lines and section views, corridors and corridor surfaces |
| Networks and points | Gravity and pressure pipe networks, COGO points and point groups |
| Drafting and sheets | Layers, entities, dimensions, blocks, tables, labels, layouts and PDF plotting |
| Exchange | Data shortcuts, LandXML, DWG and the terrain package for Revit |

Tool by tool, with the effect of each action: [reference](docs/REFERENCE.md#tools-v097-28-tools-and-163-declared-actions).

## How writes work

- **Dry run by default.** A dry run returns the plan and a single-use `confirmation_token`, bound to the drawing, to the exact request and to the plan. You apply the write with that token.
- **Re-read after the commit.** Every typed write is read back from the drawing in a new transaction. If the drawing does not hold what was asked for, the call is an error.
- **Nothing is guessed.** A missing or ambiguous name is refused, and the refusal lists the candidates.
- **It never interrupts you.** If Civil 3D is busy with a command or a dialog, the call is refused and nothing runs.

## Civil 3D next to Revit, Navisworks, MS Project and Power BI

Horizun makes one MCP server per application, and the agent carries files from one to the next. From Civil 3D, the terrain goes to [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp) as a LandXML package that Revit turns into an editable Toposolid. Which connections are tested live: [Horizun ecosystem](https://horizunhub.com/en/ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## Security and privacy

- **No network listener.** The bridge uses a local named pipe, restricted to the current Windows user, plus a 256-bit token.
- **You decide what it may do.** The default profile allows typed drawing edits; saving, exporting and arbitrary C# need a profile the owner turns on.
- **What your AI client sees.** Tool results go to the AI client you connected, under its terms.

Report a vulnerability: [SECURITY.md](SECURITY.md).

## Courses

Horizun Academy teaches, in Spanish, how to direct AI agents in construction and design work: [Academia](https://horizunhub.com/academia/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp). Free with an account: level 1 of [Opera agentes de IA desde cero](https://horizunhub.com/academia/agentes-ia-desde-cero/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## FAQ

### What is Horizun Civil 3D MCP?

Horizun Civil 3D MCP is an MCP server and a Civil 3D plug-in that connect an AI assistant to a running Autodesk Civil 3D. The assistant reads and edits the open drawing through typed tools for surfaces, alignments, profiles, corridors, pipe networks, points and sheets. It is made by Horizun Group and the Community edition is open source under Apache-2.0.

### Is there an MCP server for Civil 3D?

Yes. Horizun Civil 3D MCP is an MCP server for Autodesk Civil 3D. The Community edition, 0.9.7, has 28 tools and 163 declared actions for Civil 3D 2024 to 2026. Horizun Civil 3D MCP Pro, the current edition, has 29 tools and 532 actions and adds Civil 3D 2027 (December 2026).

### Is the free edition still available?

Yes. Community 0.9.7 remains in this repository under the Apache-2.0 licence, with its installer and source code. It is frozen: it gets no new features or fixes. Development continues in Horizun Civil 3D MCP Pro, which comes with the Horizun Pro plan and installs with Horizun Suite.

### Can Claude or ChatGPT work in Civil 3D?

Yes, with this server installed. Claude Desktop, Claude Code and Codex connect to it on the same Windows PC as Civil 3D; ChatGPT connects through OpenAI's Secure MCP Tunnel. The agent can audit a drawing, compute surface volumes, create alignments and profiles, build pipe networks, label and prepare layouts.

### Does the AI change my drawing without asking?

No. Typed writes are dry runs by default: the agent first gets the plan and a single-use confirmation token bound to that drawing and that request. The write is applied only with the token, and is then re-read from the drawing. Saving and exporting need a profile the owner enables. Changes can be undone with Civil 3D's own UNDO.

### Which Civil 3D versions does it support?

The Community edition 0.9.7 supports Autodesk Civil 3D 2024, 2025 on .NET 8 (before update 2025.2.7) and 2026, with a separate ZIP for the .NET 10 build of 2026. The Pro edition supports Civil 3D 2024, 2025, 2026 and 2027 in one package.

### Can it send terrain from Civil 3D to Revit?

Yes. The exchange tool exports a verified TIN surface as a LandXML package with a manifest, and a helper script validates it and prepares the request for Revit. Horizun Revit MCP then creates a Toposolid from it.

### Who makes Horizun Civil 3D MCP?

Horizun Group, a digital engineering firm for construction based in Miami, USA, operating since 2018. It also makes MCP servers for Autodesk Revit, Navisworks, Microsoft Project and Power BI, all at [horizunhub.com](https://horizunhub.com/en/?utm_source=github&utm_medium=readme&utm_campaign=horizun-civil3d-mcp).

## Documentation

| Document | What it covers |
|---|---|
| [Reference](docs/REFERENCE.md) | The 28 tools, the write contract, architecture, permission profiles, development |
| [Compatibility](docs/COMPATIBILITY.md) | Civil 3D years, updates and runtimes |
| [Plugin installation](docs/PLUGIN_INSTALL.md) · [ChatGPT](docs/CHATGPT.md) | Each client |
| [Capability matrix and evidence](docs/CIVIL3D.md) · [Acceptance report](docs/ACCEPTANCE_20261005.md) | What was verified live, and its limits |
| [Surfaces](docs/SURFACES.md) · [Interoperability](docs/INTEROPERABILITY.md) | Surface operations; terrain to Revit |
| [Roadmap](docs/ROADMAP.md) · [Changelog](CHANGELOG.md) | History of this edition |

## Licence and trademarks

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for Autodesk trademarks and for the work this project derives from. Autodesk, AutoCAD and Civil 3D are registered trademarks of Autodesk, Inc. Horizun Civil 3D MCP is not affiliated with or endorsed by Autodesk.
