# Queryable UX Research Repository

**This is for you if you're the only UX researcher at your company. Built on Claude Projects.**

When you're the whole research team, every "do we know anything about…?" lands on you. This turns your past research into a Claude Project your stakeholders can ask directly. If the evidence exists, they get a cited answer in seconds. If it doesn't, they come to you. You get your time back for the research that moves the needle.

## How it works

**1. Your research lives in a shared Claude Project.**

![The project home page in Claude](assets/project-home.png)

**2. Anyone asks a question in plain language and gets a cited answer.**

![A cited answer from the repository](assets/answer.png)

**3. If the answer isn't there, it says so and sends them to you.**

![The repository saying an answer isn't there](assets/not-in-repository.png)

*Screenshots are from a real Claude Project loaded with the sample data in [`examples/`](examples/). Spokeway is a fictional bike-share app.*

## Guardrails

1. **Only sources from your evidence.** No outside knowledge, no "best practices."
2. **Built not to hallucinate.** Every claim cites a file. If the answer isn't in your files, it says so.
3. **Never blends numbers.** Figures from different studies stay separate.
4. **Says how strong the evidence is.** Eight interviews are "a small sample." A test that wasn't significant is never called a win.
5. **Doesn't make decisions.** It shows the evidence and leaves the call to the team.
6. **Keeps participants anonymous.** No names, emails, phone numbers or addresses.

## Install (no coding needed)

1. **Download.** Click the green **Code** button, then **Download ZIP**.
2. **Add to Claude.** In Claude, open **Settings**, find **Skills**, and upload the zip.
3. **Set up.** In a new chat, type **"Set up my research repository."** Answer four short rounds of mostly multiple-choice questions.
4. **Make a Claude Project.** Paste the `PROJECT_INSTRUCTIONS.md` you get from setup into the Project's instructions, and upload your research files.
5. **Share the Project with your company.** Stakeholders ask their questions there.

To add a study later, share the file in a chat and say **"add this to the research repository."**

## What's inside

| | |
|---|---|
| `SKILL.md` | The Claude Skill that sets up your repository and adds new studies |
| `templates/` | The setup questions and the rules the repository follows |
| `examples/` | Sample data to try it with before loading your own |
| `evals/` | 12 trick questions that check the guardrails hold, with results |

## Privacy

- **Nothing leaves your Claude account.** The skill is instructions only.
- **No real data here.** All sample data in this repo is fictional.
- **Check your policies.** Before loading research into any AI tool, confirm your company allows it and that participant consent covers it.

## License

MIT. Free to use, copy and adapt.

---

Built by [@judyleeisme](https://github.com/judyleeisme)
