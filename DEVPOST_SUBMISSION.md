# Incident Handoff Lab — GenHacks Devpost submission draft

**Not submitted.** Rules: https://genhacks-open.devpost.com/rules. Deadline **December 26, 2026, 5 PM EST**.

## Copy-ready details

**Title:** Incident Handoff Lab

**Tagline:** An evidence-first cybersecurity handoff exercise with uncertainty-aware feedback and structured exports.

**Inspiration:** Security handoffs sometimes blur observations with hypotheses or unsupported certainty. This safe educational exercise teaches better judgment before real incidents occur.

**What it does:** Learners classify five synthetic incident records and get transparent scoring and explanations. After review, they can download a structured JSON training handoff with fictional evidence, decisions, reference classifications, unresolved items and review flags. Changing or resetting answers invalidates the previous export. The tool does not connect to live targets, collect credentials, or certify response readiness.

**Technology:** HTML/CSS, native JavaScript modules, browser Blob/JSON export, Node.js built-in tests. No external LLM or paid API is required by the candidate.

**What we learned:** A correct answer alone is not enough: the exported briefing should preserve gaps and uncertainty, and the UI must not allow an outdated answer to look confirmed.

**Test evidence:** https://github.com/Royalpuskar/incident-handoff-lab/actions/runs/45023082416 — 11 passing tests, including DOM harness checks of export invalidation. Functional branch: https://github.com/Royalpuskar/incident-handoff-lab/tree/hackathon/structured-handoff-export

**Limits:** The app is an educational synthetic tabletop scenario. Public hosting, real-browser download behavior and accessibility testing are not yet verified. No production incident integration or professional readiness certification.

**AI disclosure:** ChatGPT materially assisted in project design, source drafting, tests, documentation and this text. The entrant must verify authorship, original work, tools and third-party assets before submitting.

## Run and record an actual demo

    git clone https://github.com/Royalpuskar/incident-handoff-lab.git
    cd incident-handoff-lab
    git checkout hackathon/structured-handoff-export
    node --test engine.test.mjs
    python3 -m http.server 8000

Open http://localhost:8000/. Film the actual browser for ~90 seconds: show synthetic record -> answer and feedback -> completed and incomplete handoff -> JSON export -> modify an answer and show invalidation. Explain that it is a training artifact, not a real incident document.

## Submit on Devpost (entrant account required)

- [ ] Confirm student eligibility and join GenHacks on https://genhacks-open.devpost.com/.
- [ ] Review and authorize merge of the PR if desired; main lacks the current structured export. Or explicitly link the public candidate branch.
- [ ] Run a signed-out browser smoke test, including keyboard, mobile, download and reset. Keep proof of results.
- [ ] Record actual demo/video/screenshots if requested by the submission form; use a deployed demo URL only when verified.
- [ ] Enter title, full description, technologies, correct source link, original work and AI/tools/template disclosure.
- [ ] Complete all required form fields, click **Submit**, and save the Devpost submission URL/receipt.

**No official submission has been verified.**
