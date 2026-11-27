# 🧪 GenVI Unit Tester

👉 Generate, run and review unit tests for the VIs in your LabVIEW project. **You choose the VIs. The agent writes the tests. LabVIEW runs them. You read the report.**

> 💡 **Note:** Only generating tests uses your agent model. Running tests works without it.

---

## 🗺️ Overview

1. **Install Second Brain and the GenVI package.**
2. **Configure the agent model** in Settings.
3. **Create a GenVI knowledge set** for your LabVIEW project, choosing its LabVIEW version.
4. **Generate, run and review** the tests in GenVI Unit Tester.

> 🆕 **From version 1.1.5:** the LabVIEW version is chosen per knowledge set, in the **Add Knowledge Set** dialog, instead of in Settings. Knowledge sets created before 1.1.5 keep working without changes.

---

## ✅ Prerequisites

1. **Second Brain is installed.** Download the latest Windows build from the [Releases](https://github.com/solitontech/secondbrain-ga/releases) page. macOS support is currently unavailable and will be supported soon.
2. **The GenVI package is installed.** Download the `.vip` from the same page (`x64` or `x86` to match your LabVIEW) and install it with [VIPM](https://www.vipm.io/).
3. **An API key for your AI provider**, such as OpenAI, Azure OpenAI, Google Gemini or Anthropic. For Anthropic, [Claude Code](https://docs.claude.com/en/docs/claude-code/setup) must also be installed on this PC.
4. 🪟 **LabVIEW and the GenVI client are installed and running.** Tests run in the LabVIEW that is open on this PC. Do not run LabVIEW as administrator, and close any dialog boxes in LabVIEW.

---

## ⚙️ 1. Configure the agent model

1. Open **Settings** and go to the **Agent Model** section.
2. **Provider:** choose your AI provider from the dropdown, for example OpenAI, Azure OpenAI, Google Gemini, Amazon Bedrock, Mistral, Ollama, Microsoft Foundry or **Anthropic - Claude SDK**.
3. Fill in the fields that provider shows, such as its **API key**.
4. **Model** and **Quick model:** leave them blank to use the provider's defaults, or enter model names. The quick model is used for short jobs, such as describing a VI.
5. Click **Save and restart services**.

> 💡 **Using Anthropic (Claude):** choose **Anthropic - Claude SDK**. It runs the agents on Claude Code, which must be installed on this PC. An Anthropic API key is recommended; if you leave the key blank, your Claude subscription (`claude login`) is used. Model names must be Claude models.

![Settings: Agent Model, shown with Anthropic - Claude SDK](images/agent-model-claude-sdk.png)

---

## 🔬 2. Check LabVIEW and GenVI

🪟 **Windows only.** Ensure LabVIEW and the GenVI client are installed and running.

![LabVIEW and GenVI running](images/genvi-unit-tester/02-labview-genvi-running.png)

---

## ➕ 3. Create a GenVI knowledge set

1. In **Knowledge Sets**, click **Add Knowledge Set**.
2. **Content type:** choose **GenVI — a LabVIEW project folder**, and choose the folder that holds your `.lvproj`.
3. **LabVIEW:** pick a version marked **with GenVI**, then click **Check LabVIEW** and wait until it reports LabVIEW is ready.
4. Click **Create & ingest**, and wait until the set is ready.

![Add Knowledge Set: choosing the LabVIEW version](images/genvi-knowledge-set-labview.png)

---

## 🧪 4. Generate tests

1. Navigate to **GenVI Unit Tester** and choose the LabVIEW project for which tests need to be generated.
2. Make sure the status badges are green. If not, check the **Agent Model** in Settings and the **LabVIEW** of the knowledge set.

![Choosing a project and checking the badges](images/genvi-unit-tester/04-choose-project-badges.png)

3. Select the VI and tick its check box to generate tests for it.

![Selecting a VI](images/genvi-unit-tester/05-select-vi.png)

4. Click **Generate Tests**, then open the **Activity** tab to follow the status. Allow roughly 30 seconds to 2 minutes per VI.

![Activity tab showing test generation status](images/genvi-unit-tester/06-activity.png)

5. Check the tests generated and what each test case contains. Read the cases before you trust them: do the expected values match what the VI should do?

![Generated test cases](images/genvi-unit-tester/07-generated-tests.png)

---

## ▶️ 5. Run the tests

1. Make sure the VI is selected, then click **Run All Tests**. To run only the selected VIs, click the small arrow next to it and choose **Run Selected Tests**.

![Running the tests](images/genvi-unit-tester/08-run-tests.png)

2. Follow progress in **Activity**. When the run is complete, the results can be viewed on the VI's page.

![Test results](images/genvi-unit-tester/09-results.png)

---

## ✏️ 6. Customize the tests

Click **Customize Tests** on the right side of the VI's page to add or change test cases. You can give plain-language instructions, for example to correct a wrong expected value.

![Customizing tests](images/genvi-unit-tester/10-customize-tests.png)

---

## 📊 7. Read the reports and usage

- **Reports:** the results of each test run are listed under the **Reports** tab.

![Reports tab](images/genvi-unit-tester/11-reports.png)

- **Usage:** open the **Usage** tab to see the cost of generating the test cases.

![Usage tab](images/genvi-unit-tester/12-usage.png)

> 💡 **Note:** The cost shown is an estimate. Your AI provider's own console is the real bill.

---
