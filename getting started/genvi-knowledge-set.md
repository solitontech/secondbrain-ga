# 🔬 Create a GenVI Knowledge Set

👉 A GenVI knowledge set reads the VIs, controls and relationships in a LabVIEW project folder, so a coding agent can answer questions about that project through Second Brain.

> 💡 **Note:** Parsing needs no LLM. A rebuild writes only what changed.

<p align="center">
  <a href="https://www.youtube.com/watch?v=Pb9GfldMgL8">
    <img src="https://img.youtube.com/vi/Pb9GfldMgL8/maxresdefault.jpg?v=2" alt="GenVI walkthrough video" width="640">
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=Pb9GfldMgL8"><b>▶️ Watch the video walkthrough on YouTube</b></a>
</p>

> 🆕 **Changed in version 1.1.5:** the video shows the LabVIEW version and the allowed folders being set in **Settings**. Both are gone from Settings. The LabVIEW version is now chosen per knowledge set, in the **Add Knowledge Set** dialog (step 1 below), and no folder setting is needed. Knowledge sets created before 1.1.5 keep working without changes.

---

## 🗺️ Overview

1. **Install the GenVI package:** install the `.vip` from the [Releases](https://github.com/solitontech/secondbrain-ga/releases) page using VIPM.
2. **Create a project**, then add a **GenVI knowledge set** to it, point it at your LabVIEW project folder and choose its LabVIEW version.
3. **Use it with your AI coding agent** through MCP.

---

## ✅ Prerequisites

1. The **GenVI** package is installed. Download the `.vip` from the [Releases](https://github.com/solitontech/secondbrain-ga/releases) page (`x64` or `x86` to match your LabVIEW) and install it with [VIPM](https://www.vipm.io/).
2. 🪟 **LabVIEW is running** whenever you create the knowledge set or your agent reads from it.

---

## ➕ 1. Add the knowledge set

First create a project to hold the knowledge set, or open an existing one. Then go to **Second Brain → Knowledge Sets → Add Knowledge Set**.

![Add Knowledge Set dialog with GenVI selected](images/genvi-add-knowledge-set.png)

1. **Name:** enter a name, for example `lv-examples`.
2. **Content type:** choose **GenVI — a LabVIEW project folder**.
3. **LabVIEW folder:** click **Choose LabVIEW folder**, or type a path and click **Add**.
   - The folder must hold the `.lvproj`. Subfolders are included.
   - You can add more than one folder.
4. **Project:** leave it on _Every .lvproj in the folder_, or pick a single project.
5. Click **Preview** to see what will be ingested. For example: _109 VIs, 22 controls, 434 relationships, 81 referenced but not read (vi.lib and similar)_.
6. **LabVIEW:** open the dropdown and select a version marked **with GenVI**. Click **Check LabVIEW** and wait for _"LabVIEW (64-bit) with GenVI is ready. VI Server is ready."_ ✅

   ![Choosing the LabVIEW version for the knowledge set](images/genvi-knowledge-set-labview.png)

7. Click **Create & ingest**. Ingestion starts as soon as the set is created.

---

## 🔌 2. Connect a coding agent

Go to **Open Agents → Integrations & MCP**.

![Integrations & MCP page showing the Claude Code setup](images/integrations-mcp-claude-code.png)

1. Under _What the tool will be able to read_, choose a single project or **Every project**.
2. Select your tool: Claude Code, Claude Desktop, GitHub Copilot, Cursor, Codex CLI, or Anything else.
3. Follow the setup steps shown for your tool.

---

## 🧪 3. Check that it works

Ask your agent:

> Use the secondbrain tools to list my workspaces, then tell me what is in the first one.

A working connection names your real projects and knowledge sets. ✅

You can then ask about the LabVIEW project, for example _"What does the niDMM example do?"_

> 💡 **Note:** Keep LabVIEW running while you ask. If reading a large VI times out, see [Troubleshooting](../TROUBLESHOOTING.md).

---

## ⚙️ Optional: configure the agent model

Needed only to use **Ask the Second Brain** or **GenVI Unit Tester** inside the app.

1. Open **Settings** and go to the **Agent Model** section.
2. **Provider:** choose your AI provider from the dropdown, for example OpenAI, Azure OpenAI, Google Gemini, Amazon Bedrock, Mistral, Ollama, Microsoft Foundry or **Anthropic - Claude SDK**.
3. Fill in the fields that provider shows, such as its **API key**.
4. **Model** and **Quick model:** leave them blank to use the provider's defaults.
5. Click **Save and restart services**.

> 💡 **Using Anthropic (Claude):** choose **Anthropic - Claude SDK**. It runs the agents on [Claude Code](https://docs.claude.com/en/docs/claude-code/setup), which must be installed on this PC. An Anthropic API key is recommended; if you leave the key blank, your Claude subscription (`claude login`) is used.

![Settings: Agent Model, shown with Anthropic - Claude SDK](images/agent-model-claude-sdk.png)
