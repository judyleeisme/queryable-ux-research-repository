# Setup interview

Four short rounds. Most questions are multiple choice with a recommended default, so the person can click through.

**How to ask:**
- If you have a tool for clickable multiple-choice questions, use it for every question marked [choice]. Put the default option first and label it "(Recommended)". The person can always type their own answer instead.
- If you don't have one, ask in plain text with numbered options, and tell them they can reply with just the numbers (for example "1, 2, 1").
- Ask [short answer] questions in plain text, all of a round's questions in one message.
- Keep each round to one message. After each round, say in one line what you saved.

Assume the person is a researcher team of one: they own the repository, steward the data, and receive the research requests, unless they say otherwise.

---

## Round 1: You and your people

1. [short answer] **Who are you, and how should people reach you?** Ask it in these words: "Your repository is company-facing. When someone wants to go deeper on a finding, they'll contact you. What name, title, and email (or chat handle) should every answer show?" Example: "Judy Lee, UX Research, judy@example.com." Ask this one first, on its own, before the clickable questions.
2. [short answer, optional] **What's your company or team called?** It fills in "what ___ already knows." Ask it in the same message as question 1. Reply "skip" to use "our team."
3. [choice] **What do you call the people you research?**
   - Customers (Recommended)
   - Users
   - Members
   - Something else (type it)
4. [choice] **What should the repository be called?**
   - Queryable UX Research Repository (Recommended)
   - [Your team name] Research Repository
   - Something else (type it)

## Round 2: Your research

5. [choice, multi-select] **What kinds of research are you uploading?** Pick all that apply.
   - User research: interviews, usability tests, surveys, syntheses (Recommended)
   - Voice of the customer: support call reasons, NPS/CSAT themes, reviews
   - Experiments: A/B test readouts
   - Analytics: KPI snapshots, metric definitions
6. [choice] **Does another team own any of this research?** Their name shows up when someone has a data question about it. (Only asked if they picked more than user research.)
   - No, it's all mine (Recommended)
   - Yes (type who owns which kind, e.g. "A/B tests: Growth team")
7. [choice] **Do your A/B tests have ID numbers people use to ask about them?** For example, "What did EXP-142 find?" If so, the repository matches the number to the right test. (Only asked if they picked experiments.)
   - No, people use the test name (Recommended)
   - Yes (type an example, e.g. "EXP-142")

## Round 3: Your files

8. [choice] **How should files be named?**
   - Use the built-in format (Recommended): `UXR_ONBOARDING_INT_2026-03_first-week-interviews.md`
   - I already have an ID system (describe it)
9. [choice] **When someone wants the full report, where should the answer send them?** Every answer ends with this pointer.
   - The Files section of this Claude Project, where you upload everything (Recommended)
   - A shared drive or wiki (paste the link)

## Round 4: Privacy and style

10. [choice] **How should it refer to research participants?**
    - Role and details only: "a customer in her 30s." Never names. (Recommended)
    - First name plus details. Never last names, emails, phones, or addresses.
11. [choice] **How should it refer to coworkers named in your files?**
    - By role: "the product manager." (Recommended)
    - By full name and title
12. [choice] **Who makes product decisions?** The repository never tells people what to build. When a question asks for a decision, it shares the evidence and says, for example, "That's a call for the product team."
    - The product team (Recommended)
    - Leadership
    - Something else (type it)
13. [choice] **Keep the "What next?" menu at the end of answers?**
    - Yes (Recommended)
    - No
14. [short answer, optional] **Any writing rules?** For example "no em dashes" or "British spelling." Reply "none" to skip.

---

## Defaults that are not asked

Keep these unless the person brings them up. They can edit them later in `CONFIG.md`.

- Large sample that earns a ☑ on its own: 200+
- Flag evidence older than: 18 months
- Analytics snapshot is stale after: one quarter
- Live dashboards: "ask the data steward"
- PII reports and research requests go to: the owner
- Former IDs column: off
