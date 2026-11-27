# Second Brain

Second Brain turns your documents, code and LabVIEW projects into a connected memory. You can explore it visually, ask questions in plain language, and share it with your AI tools over MCP.

## Data Privacy

1. **Your data stays on your machine.** Everything you upload into Second Brain, including documents, code, LabVIEW projects and the knowledge sets built from them, is stored on the computer where it runs. Its services run locally and are not reachable from other computers.
2. **AI processing goes to the provider you configure.** When Second Brain uses AI on your data, such as generating unit tests from a VI, it sends that data to the AI provider you set up in Settings. That provider's own privacy and data-retention terms apply to the data it receives.
3. **You choose which AI agents connect.** Second Brain provides an MCP server that AI agents of your choice can connect to, such as Claude Code, GitHub Copilot or Cursor. You decide which projects each connected agent can read. Anything an agent reads from Second Brain goes to that agent's AI service, under that service's terms.

![How Second Brain works: requirements, firmware, LabVIEW projects, datasheets and test procedures are read in, connected into one memory, shared with every AI agent over MCP, and traced into cited answers](docs/second-brain-concept.svg)

## Knowledge sets

|     | Knowledge set | What you get                                                    |
| --- | ------------- | --------------------------------------------------------------- |
| 📄  | **Document**  | Files turned into searchable chunks, entities and relationships |
| 💻  | **Code**      | A structural memory of a repository                             |
| 🔬  | **GenVI**     | A call and membership memory of LabVIEW source                  |

## ⭐ Now with GenVI

Second Brain understands **LabVIEW source**. Point it at a folder of GenVI code and it builds a **GenVI knowledge set**: a memory of your projects, libraries, classes, VIs and typedefs, along with their calls and membership.

- **Explore** how your VIs call each other, visually
- **Ask** questions about your LabVIEW codebase in plain language
- **Rebuild incrementally**: only changed files are re-parsed
- **Connect AI tools** through MCP so your assistants can query the same memory

> **Supported LabVIEW versions:** LabVIEW 2020 and above. Support for LabVIEW 2013 to 2019 is coming soon.

## And everything else

|     | Feature                  | Description                                                                              |
| --- | ------------------------ | ---------------------------------------------------------------------------------------- |
| 🕸️  | **Knowledge Explorer**   | See exactly what was stored, as an interactive map                                       |
| 💬  | **Ask the Second Brain** | An agent picks the right retrieval tools and answers with citations. Runs on Claude Code |
| 🧪  | **GenVI Unit Tester**    | Generates, runs and reports unit tests for your VIs. Runs on Claude Code                 |

## Download and install

Download the latest build from the [Releases](../../releases) page.

> **Platform support:** Second Brain currently runs on **Windows** only. macOS support is currently unavailable and will be supported soon.

### Prerequisites

- **Windows** with **four free ports** in the range 7275-7280 (see [Ports](#ports)).
- **Claude Code**, only for Ask the Second Brain and GenVI Unit Tester, which run on it: installed on the same PC. An Anthropic API key is recommended; without one, your Claude subscription (`claude login`) is used. See [Set up Claude Code](https://docs.claude.com/en/docs/claude-code/setup).
- **LabVIEW 2020 or later** and the **GenVI package**, only for GenVI knowledge sets and GenVI Unit Tester.

Each release has these downloads:

- **Second Brain application:** install the `.exe` on Windows.
- **GenVI package** (`.vip`, only needed for GenVI knowledge sets): install it with [VIPM](https://www.vipm.io/). Pick the `x64` or `x86` file to match your LabVIEW. Then follow the [GenVI knowledge set guide](getting%20started/genvi-knowledge-set.md).

> The Windows installer is digitally signed. Sometimes there might be a security warning popped up for the first time you install or open it. This is expected. Follow the steps for your system below.

### Windows

1. Download the `.exe` installer from Releases.
2. Sometimes, your browser may warn that the file is not commonly downloaded. Choose **Keep** (in Edge: `...` → **Keep** → **Keep anyway**).
3. Run the installer. If Windows SmartScreen appears, click **More info** → **Run anyway**.

### macOS

macOS support is currently unavailable and will be supported soon.

### Ports

Second Brain runs its services on your machine and needs **four free ports in the range 7275-7280** (normally 7275, 7276, 7277 and 7278). Make sure these ports are not in use by other applications before you start it. If one is busy, the app picks the next free one in the range, so any four of the six ports being free is enough.

These ports are used on your machine only and are not reachable from other computers, so no firewall changes are needed.

## Getting started

Once Second Brain is installed, follow the [GenVI knowledge set guide](getting%20started/genvi-knowledge-set.md) to configure it and build your first knowledge set. For LabVIEW unit tests, see the [GenVI Unit Tester quick start](getting%20started/genvi-unit-tester.md).

## Troubleshooting

See the [troubleshooting guide](TROUBLESHOOTING.md) for common issues, such as a large LabVIEW VI timing out when it is read.

## Help and support

For help and assistance, contact **[secondbrain@solitontech.com](mailto:secondbrain@solitontech.com)**.

To report a bug or request a feature, file it in the [Issues](../../issues) section.

---

<sub>© Soliton Technologies</sub>
