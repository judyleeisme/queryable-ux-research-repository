# Queryable UX Research Repository

**This is for you if you're the only UX researcher at your company. Built on Claude Projects.**

This queryable UX research repository lets your stakeholders query your second research brain directly, so you can focus on the foundational research that moves the needle.

I built the first version for my own team as the only UX researcher there. This is the public version, stripped of all company data, so you can set up your own.

**[Download the skill (.zip)](https://github.com/judyleeisme/queryable-ux-research-repository/raw/main/queryable-ux-research-repository.zip)**

<p align="center">
  <img src="assets/demo.gif" alt="Asking the research repository a question in Claude and getting a cited answer" width="720">
</p>

## How it works

### 1. Your research goes into one shared Claude Project

Upload your past research: interview readouts, surveys, support themes, A/B test results, and metric snapshots. Each file gets a source ID, and one source manifest lists every study with its method, sample size, date, and status. That catalog is what lets every answer cite exactly where a claim came from, and flag sources that are small, raw, or out of date.

<p align="center">
  <img src="assets/source-files.png" alt="The Project's research files and source manifest" width="720">
</p>

### 2. Stakeholders ask, and get a cited answer

A PM, designer, or exec asks in plain language. The answer leads with the main finding, says how strong the evidence is, notes any data problems, and lists its sources. It ends with your name and how to reach you.

<p align="center">
  <img src="assets/cited-answer.png" alt="A cited answer from the repository" width="720">
</p>

### 3. When the evidence isn't there, it says so

No guessing, and no filling gaps with "best practices." It names the closest related evidence, then gives the person a one-line research request to send you. Those requests show you what to research next.

<p align="center">
  <img src="assets/not-in-repository.png" alt="The repository saying an answer isn't there" width="720">
</p>

*Screenshots are from a real Claude Project loaded with the fictional sample data in [`examples/`](examples/).*

## Guardrails

1. **Only sources from your evidence.** No outside knowledge, and no "best practices."
2. **Built not to hallucinate.** Every claim cites a file. If the answer isn't in your files, it says so.
3. **Never blends numbers.** Figures from different studies stay separate.
4. **Says how strong the evidence is.** Eight interviews are "a small sample." A test that wasn't significant is never called a win.
5. **Doesn't make decisions.** It shows the evidence and leaves the call to the team.
6. **Keeps participants anonymous.** No names, emails, phone numbers, or addresses.

## Install (no coding needed)

1. **Download.** Click **[Download the skill (.zip)](https://github.com/judyleeisme/queryable-ux-research-repository/raw/main/queryable-ux-research-repository.zip)**. Don't unzip it.
2. **Add to Claude.** In Claude, open **Settings**, find **Skills**, and upload the zip.
3. **Set up.** In a new chat, type **"Set up my research repository."** Answer four short rounds of mostly multiple-choice questions.
4. **Add your research.** In the same chat, share your readouts, transcripts, and test results, and say **"add these to the research repository."** Claude names each file, flags personal information, and catalogs it in the source manifest.
5. **Make a Claude Project.** Paste the `PROJECT_INSTRUCTIONS.md` from setup into the Project's instructions. Upload `SOURCE_MANIFEST.md` and the research files Claude gave back.
6. **Share the Project with your company.** Stakeholders ask their questions there.

To add a study later, share the file in a chat and say **"add this to the research repository,"** then upload the new file and the updated manifest to the Project.

## FAQ

Click a question to expand it.

<details>
<summary><b>Can I use this at work?</b></summary>

Only if your company allows Claude for work data. Use your company's Claude account, not a personal one. Check with IT or legal if you're not sure. Confirm that your participant consent covers it.

</details>

<details>
<summary><b>Do I need to know how to code?</b></summary>

No. You download one file, upload it to Claude, and answer setup questions.

</details>

<details>
<summary><b>Which Claude plan do I need?</b></summary>

You need a plan with Skills and Projects. Sharing a Project with coworkers is a feature of Claude's team plans. Plans change, so check Claude's help center for what yours includes.

</details>

<details>
<summary><b>Does my research get sent anywhere?</b></summary>

No. The skill is a set of instructions. It doesn't call outside services or collect data. Your files stay in your Claude account.

</details>

<details>
<summary><b>Will it make things up?</b></summary>

It's built not to. It answers only from your files and cites every claim. It says "This isn't in the repository" when the evidence isn't there. The [`evals/`](evals/) folder has the 12 trick questions I used to test this.

</details>

<details>
<summary><b>My research files are messy. Does that matter?</b></summary>

Less than you'd think. Share a readout, a transcript, or a test result in a chat and say "add this to the research repository." Claude cleans up the file, flags personal information, and writes the catalog entry.

</details>

<details>
<summary><b>Can I try it before loading my own research?</b></summary>

Yes. Load the sample files in [`examples/`](examples/) into a Claude Project and ask away. All of the sample data is fictional.

</details>

## What's inside

| | |
|---|---|
| `queryable-ux-research-repository.zip` | The skill, ready to upload to Claude |
| `skill/` | The same skill, unzipped, so you can read how it works |
| `examples/` | Sample data to try it with before loading your own |
| `evals/` | 12 trick questions that check the guardrails hold, with results |

## License

MIT. Free to use, copy, and adapt.

---

Built by [@judyleeisme](https://github.com/judyleeisme)
