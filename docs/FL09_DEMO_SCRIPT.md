# FL-09 — 3–5 minute live demo narration

**Target duration:** about 4 minutes. Record the actual notebook and terminal/browser, not slides. Use the executed root notebook §capstone.ipynb§.

## Before recording
- Open the public GitHub repository and the Colab notebook.
- Make sure the notebook runtime is connected and the dataset is accessible.
- Start screen recording with microphone audio.
- Run the notebook live from top to bottom (or restart runtime first, then Run all). Do not edit outputs to make the run look better.
- Keep client identifiers and private data off-screen.

## Narration and screen actions

### 0:00–0:35 — Introduce the real problem
**Show:** personal portfolio at https://ikram-portfolio-silk.vercel.app/, then GitHub repository, notebook title, and Lane 2 heading.

**Say:** “Hello, I’m Md. Ikram Hossain, a CSE student at Presidency University. This is my FlyRank ML capstone: Content Refresh Prioritization. The practical problem is that editors have more content pages than they can review at once. I’m testing whether staleness and estimated search demand can help rank eligible pages for human review. This is a decision-support queue, not an automatic content editor.”

### 0:35–1:15 — Data and design decision
**Show:** data-loading cell and eligibility/feature section; run the cells.

**Say:** “The notebook uses the anonymized 30,000-row starter snapshot. I chose two signals: days since last update and search volume. A page is eligible when it is at least 90 days old since its last update and has positive estimated search volume. My design decision was to keep the feature set narrow and interpretable, and use a transparent Week-4 rule as the baseline before judging a learned model.”

### 1:15–2:05 — Leakage and validation
**Show:** grouped split and leakage assertions; run the cell and point to the printed results.

**Say:** “The target is the snapshot field trend_direction equals down. I do not use that target field or trend_pct as input features. I split by client group, not by random rows, so the same client does not appear in both training and test. The notebook confirms zero client overlap and zero content-item overlap. The test set contains four held-out client groups. This is grouped validation, not a time-based future test.”

### 2:05–3:05 — Compare results honestly
**Show:** baseline/model comparison table and error/importance output.

**Say:** “Here are the results on the same held-out test rows. The baseline has Precision at 20 of 0.60, Precision at 50 of 0.78, and Average Precision of 0.7553. Logistic Regression has 0.60, 0.80, and 0.7546. So the model ties at the top 20, improves the top 50 by two percentage points, but is slightly lower on Average Precision. This is a mixed result; I cannot claim that the model clearly beats the baseline.”

### 3:05–3:40 — Show the practical output
**Show:** charts and anonymized Top-10 ranked recommendation table.

**Say:** “The notebook produces charts and a Top-10 anonymized review queue. The page labels are newly generated placeholders, not source identifiers. An editor would use the score and reason codes to decide what to inspect, then verify the real page in an authorized system.”

### 3:40–4:15 — Limitation and close
**Show:** limitations section in the notebook or README.

**Say:** “The most important limitation is that down is a retrospective snapshot proxy, not a future outcome. This study cannot prove that refreshing a page will cause traffic to recover. It also uses only two signals and only four held-out client groups. My next step would be to validate on approved longitudinal data and measure outcomes after real editorial changes. My portfolio is available at ikram-portfolio-silk.vercel.app, and the code and research paper are linked from my final submission index. Thank you.”

## Recording checklist
- [ ] 3–5 minutes, with clear narration.
- [ ] Live end-to-end notebook run visible.
- [ ] One design decision explained: narrow two-signal scope and transparent baseline.
- [ ] One limitation explained: retrospective proxy label and no causal refresh-impact estimate.
- [ ] Results shown accurately, including the mixed comparison.
- [ ] No slides, private client identifiers, or unsupported claims.
- [ ] Upload the recording and paste its public/unlisted URL into the FL-09 showcase thread and final index.