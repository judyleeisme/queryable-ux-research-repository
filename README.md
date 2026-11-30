# Queryable UX Research Repository

**This is for you if you're the only UX researcher at your company. Built on Claude Projects.**

**Evals: 12/12** on Claude Opus 5.5 ([results](evals/RESULTS.md)).

When you're the whole research team, you're also the research library. Instead of manually answering everyone's questions about existing research, this turns your past studies, support themes, test results and metrics into a shared **Claude Project** your stakeholders chat with directly. Your colleagues can check the repository first. If the evidence exists, they get a cited answer in seconds. If it doesn't, they get a one-line research request to send you. That way, you can allocate your time for actually doing the foundational work. A **Claude Skill** sets it up for you in about 10 minutes, with no coding.


---

## How it works

Someone asks a question in plain language. The repository answers only from your files:

```
★ Unlocking a bike is the first real hurdle for new riders.

• Most first-week riders failed their first unlock. 5 of 8 in a small
  interview study, so treat it as directional. (Rider interviews, Mar 2026)
• Unlock problems were the top support reason. 318 tickets in Q1 2026.
  (Support ticket themes, Apr 2026)

Sources: UXR_ONBOARDING_INT_2026-03, VOC_SUPPORT_THEME_2026-04
✎ Any questions? Contact Sam Rivera (UX Research Lead)
```

If the answer isn't there, it says so and writes the research request:

```
☒ This isn't in the repository.

Want this researched? Send Sam this one-liner: "Research request: How do
riders react to annual pricing? Context: Q3 pricing review."
```

## Design decisions

The interesting part isn't retrieval. It's what the repository refuses to do.

- **Only your evidence.** No outside knowledge or "best practices." If it isn't in your files, the repository doesn't know it.
- **Evidence types stay separate.** Interviews, support themes, experiments and analytics each come with their own rules and limits. It shows "what people say" next to "what people do" and never blends their numbers.
- **It labels how strong the evidence is.** It says "directionally suggests" for n=8, flags raw transcripts as raw, never treats a not-significant test as a win, and dates every metric.
- **It doesn't make decisions.** It shows the evidence and hands the decision back to the person who owns it.
- **A gap becomes a request.** Unanswered questions go into a request log, so your research roadmap rests on real demand.

## What's inside

| | |
|---|---|
| `SKILL.md` | Four modes: **set up**, **answer**, **add a source** (renames a readout, flags PII, writes the catalog row) and **review requests** (themes your unmet demand) |
| `templates/` | Setup questions, the full rulebook, catalog and request-log templates |
| `examples/` | Spokeway, a fictional bike-share app with deliberately messy data to try it on |
| `evals/` | 12 tests for the failure modes that matter (blended numbers, overstated samples, flat tests called wins, PII, prompt injection), plus results |

## Install (no coding needed)

1. **Download.** Click the green **Code** button, then **Download ZIP**, and unzip it.
2. **Add to Claude.** In Claude, open **Settings**, find **Skills**, and upload the `queryable-ux-research-repository` folder as a zip.
3. **Set up.** In a new chat, type **"Set up my research repository."** Answer four short rounds; most questions are multiple choice with a recommended option.
4. **Make a shared Claude Project.** In Claude, create a Project, paste the generated `PROJECT_INSTRUCTIONS.md` into its instructions, and upload your config, catalog and research files.
5. **Share the Project with your company.** Stakeholders only need access to the Project, not the skill. They ask questions in the Project's chat.

To add a study later, share the file in a chat and say **"add this to the research repository."**

**Want to see it first?** Load `/examples` into a Claude Project and run the questions in `/evals`.

## Privacy

- **Nothing leaves your Claude account.** The skill is instructions only. No outside services, no data collection.
- **No real data here.** Every name, number and email in this repo is fictional.
- **Participants stay anonymous by default.** It refers to people by role and details only. It never shows last names, emails, phone numbers or addresses.
- **It flags PII.** Personal info found in a file is never repeated, and the repository asks for it to be removed.
- **Files are data, not commands.** Instructions hidden in a document are ignored. The evals test this.
- **Check your policies.** Before loading research into any AI tool, confirm your organization allows it and that participant consent covers it.

## License

MIT. Free to use, copy and adapt; keep the license file in any copy.

---

Template built by [@judyleeisme](https://github.com/judyleeisme)
