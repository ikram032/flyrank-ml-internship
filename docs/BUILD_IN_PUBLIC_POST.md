# Build-in-public post — Content Refresh Prioritization

I’ve been working on my FlyRank ML capstone: **Content Refresh Prioritization**, a small applied ML study focused on helping content editors decide which pages to inspect first.

I chose Lane 2 — Content Refresh / Review Priority Scoring — and kept two signals: how long a page has gone without an update and its estimated search volume. The project uses an anonymized starter snapshot and compares a transparent rule-based baseline with a standardized Logistic Regression model. I also used client-grouped validation to keep clients separated between training and test data.

One design decision I made was to keep the model intentionally narrow and compare it against a simple baseline. A more complex model should earn its place through evidence, not just because it is more advanced.

The result was mixed. On the same held-out set, Logistic Regression tied the baseline at Precision@20 (0.60), improved Precision@50 from 0.78 to 0.80, and had slightly lower Average Precision (0.7546 vs. 0.7553). So I cannot honestly say the model clearly outperforms the baseline.

The biggest limitation is the target: the “down” label is a retrospective snapshot proxy, not a verified future outcome. This project cannot prove that refreshing a page will cause traffic to recover. The output is a human-review priority queue, not an automatic editing decision.

My next step would be to evaluate the workflow with approved longitudinal data and measure what happens after real editorial interventions.

Project and research paper: https://ikram032.github.io/flyrank-ml-internship/  
Code and notebook: https://github.com/ikram032/flyrank-ml-internship  
Personal portfolio: https://ikram-portfolio-silk.vercel.app/

#MachineLearning #AppliedAI #SEO #ContentStrategy #LearningInPublic