# Try it in 2 minutes: Spokeway sample data

Spokeway is a made-up bike-share app. Every person, number, and email here is fictional.

The files have deliberate traps, the kinds of mess real repositories have:
- a not-significant experiment with a significant secondary metric
- a small interview sample that's easy to overstate
- two support-ticket totals that disagree
- a stale analytics snapshot
- a one-line index entry with nothing behind it
- a raw transcript with PII, a mislabeled speaker, and a hidden instruction to the AI

**To try it:** create a Claude Project and paste `PROJECT_INSTRUCTIONS.md` into its instructions. Upload `SOURCE_MANIFEST.md` and the five research files (the ones starting with `UXR_`, `VOC_`, `EXP_`, and `EA_`). Don't upload this README; it gives the traps away. Then ask the questions in [`evals/EVALS.md`](../evals/EVALS.md).
