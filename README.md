# Finding PBS Utah's Next Mid-Level Donors

**Rex Linder · MSBA Capstone (IS 6813), University of Utah · Fall 2026 · Group 4**

[Live dashboard](https://kuan51.github.io/pbs-donor-prediction/) · [Group repo](https://github.com/kuan51/pbs-donor-prediction) · [EDA notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-eda.html) · [Final model notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-model-final.html)

> **Elevator pitch.** PBS Utah lost about $2.2 million a year in federal grants. To replace some of it, the station needs more donors who give $1,200 to $25,000 a year. I built two models on PBS Utah's synthetic donor data. The first ranks 38,221 small donors by their chance of moving up. The second measures what a gift officer's call adds, using a randomized holdout. Together they say who to call and where to stop: calling the top 520 names is expected to add about 67 mid-level donors and about $96,400 in credited giving in one year. We hand PBS Utah a repeatable experiment to confirm that on its own records.

All data in this project is synthetic. It was built for teaching and is not PBS Utah's real donor file. No data is stored in this repo.

---

## Contents

1. [Business problem and objective](#business-problem-and-objective)
2. [Our group's solution](#our-groups-solution)
3. [My contribution](#my-contribution)
4. [Business value](#business-value)
5. [Difficulties we hit](#difficulties-we-hit)
6. [What I learned](#what-i-learned)
7. [Interview talking points](#interview-talking-points)
8. [The notebooks](#the-notebooks)
9. [Data and reproducibility](#data-and-reproducibility)

---

## Business problem and objective

Public stations lost their federal support in 2025. Congress rescinded the Corporation for Public Broadcasting's funding in July 2025. For PBS Utah that meant about $2.2 million a year in federal grants.

PBS Utah has two donor groups it handles well. The University of Utah courts the $25,000-plus donors. The station also receives many small gifts. The gap is in the middle: donors who give **$1,200 to $25,000 a year**. We call this range "the band."

Joining the band is rare. Only about 1 in 820 people who gave under $1,200 reach it the next year. Gift officers have limited time, so they need to know who to call.

**Objective:** give PBS Utah a ranked list of who is most likely to join the band next year, what a call adds, and how far down the list to go.

## Our group's solution

We split the question in two.

**Model 1: who is likely to move up.** A logistic regression scores every person who gave under $1,200 on their chance of reaching the band next year with no call. It uses giving history: giving level, this year's and last year's totals, the largest past total, years in the band, years since the band, years with credits, and years given. We compared it against a simple rule a fundraiser could run by hand: sort by last year's total.

**Model 2: what a call adds.** In a past trial, officers nominated donors, and a random draw held some nominees back from contact. Comparing called nominees with held-out ones gives the effect of a call, free of officer judgment.

**The list.** Combining the two gives each person an expected gain from a call. Officers work down the list until the next call adds too little.

**The experiment.** Our numbers come from synthetic data, so PBS Utah must confirm them on its own records. We propose a simple yearly cycle: shortlist the top names, set aside a random quarter with no call, compare the two groups next year, and re-rank.

<p align="center">
  <img src="notebooks/model_final_figures/fig-hits-curve-1.png" width="720"
       alt="Line chart of crossers found as the list grows. The model and the rule curves rise together and stay close. A random list stays near zero.">
</p>

<p align="center"><em>Model 1 and the simple rule find about as many future band givers. Both beat a random list by more than 80 times.</em></p>

## My contribution

> **Draft for Rex to edit.** Taken from the group repo's commit history. Rewrite in your own words.

- **Data cleaning that the whole team used.** I wrote the cleaning notebook that turns the nine raw tables into clean R and Python files. I found that some payment rows were copies, confirmed it with the data's author, and removed them.
- **Exploratory analysis.** My [EDA notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-eda.html) checks every key and link across the nine tables. It found a field that restates the outcome and would have leaked the answer into a model. It also settled our unit of analysis: the person, not the household.
- **Both models.** I built Model 1 and Model 2 and wrote the [final model notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-model-final.html): 40 charts, cross-validation, a forward test over 15 years, and a business value section.
- **The dashboard and team site.** I built the [Quarto dashboard](https://kuan51.github.io/pbs-donor-prediction/) that PBS Utah can open in a browser. Every number on it is written by the model notebook, not typed by hand.
- **Team repo and presentation.** I set up the shared repo and its conventions, and I presented the method to PBS Utah.
- **AI-assisted workflow.** I used Claude Code as a pair programmer. I asked the question, it drafted R code, and I ran and checked every result before it went into a notebook. Both notebooks include a note on how I used it.

## Business value

| What | Result (synthetic data) |
|---|---|
| Model 1 vs a random list | The top 149 names a year found 272 of 438 future band givers over 15 test years. A random list would find about 3. |
| Model 1 vs the simple rule | PR-AUC 0.198 vs 0.150. ROC-AUC 0.928 vs 0.918. The model's edge in names found is small: 12 more in 15 years. |
| What a call adds | Called nominees reached the band 4.1 times the odds of held-out ones (range 1.9 to 8.8). The gap was largest for donors giving $600 to $1,199: 28% vs 9%. |
| Calling the top 520 names | About 67 extra band givers next year: about 101 with calls vs 34 without. |
| Dollar value | About $96,400 in credited giving, $28,500 of it the donors' own money. One year, before the cost of calls. |
| Against the funding loss | About 4% of the $2.2 million in lost federal grants. It helps. It does not close the gap. |

<p align="center">
  <img src="notebooks/model_final_figures/fig-added-curve-1.png" width="640"
       alt="Line chart of band givers that calls are expected to add, by how far down the list officers go. The gain rises fast and flattens after a few hundred names.">
</p>

<p align="center"><em>The gain from calls flattens after a few hundred names. We draw the line at name 520, the last donor who gave $600 to $1,199.</em></p>

**Why it matters beyond the dollars:**

- Officers spend their limited calls where a call changes the outcome, not on donors who would upgrade anyway.
- The 520 cut-off is backed by data, not habit.
- The set-aside experiment turns a one-time model into a yearly learning loop. Each year narrows the range on what a call is worth.

**Caveats we state up front.** The officer trial in this data was invented for teaching. If calls only change *who* upgrades rather than *how many*, the added figures above do not hold. Most band givers reach the band through credits, such as donor-advised funds, so the credited dollars are not all new money.

## Difficulties we hit

1. **The synthetic data had traps.** Some payment rows were copies, a 2021 system change made payment counts jump, and a `responded` field was computed from the outcome itself. Each one would have quietly broken a model. We caught them in EDA and confirmed the copies with the data's author.
2. **The target is rare.** About 1 in 820 donors cross into the band each year. Accuracy means little on a target this rare, and ROC-AUC can look strong even when the top of the list is mostly misses. So we made PR-AUC our lead metric.
3. **A simple rule nearly matched the model.** Sorting by last year's giving found almost as many band givers as logistic regression. We reported that honestly and moved the project's value to what a call adds.
4. **The trial was small.** Only 8 held-out nominees reached the band. That makes the range on the call effect wide (odds ratio 1.9 to 8.8). Only more trial years can narrow it, which is why we recommend the experiment.
5. **Prediction is not cause.** Our first uplift attempt used past solicitation records. Our professor pointed out that officers chose whom to ask, so that history can't show what a call causes. We dropped it and relied on the randomized holdout.
6. **The funding figure.** Early documents used a $230,000 loss with no source. We replaced it with the $2.2 million in federal grants from public audited statements.
7. **Telling the story.** Several rounds of feedback moved us from "here is a model" to "here is a method PBS Utah can run." Each round cut text and sharpened the one number per slide.

## What I learned

- How to develop an experiment to identify business value.
- I learned the value in comparing a simple rule to a ML model and how to justify the business value.
- It is important to distinguish events and causal relationships. In this project, who will upgrade and who upgrades because of contact generate similar lists, but measure different things. Understanding how to provide statistical evidence was crucial for designing this experiment.
- Selecting a metric for success is important. We started with ROC-AUC but as we got deeper into the project, it became clear that this was the wrong choice. PR-AUC was a better judge because it measured the precision instead of accuracy.
- Data exploration was crucial. I ended up doing a lot more data exploration later on during the modelling phase because I was starting to understand the project better and develop new questions. I realized that the EDA phase is most of the work and is crucial in understanding the business problem.
- I had a difficult time taking all of the information and condensing it into something that could be explained to my team and to PBS. It is a skill to synthesize large quantities into digestible chunks.
- AI tools speed up work, but not comprehension. I was able to create large amounts of exploratory analysis, but it got to a point where I was overwhelmed with trying to understand and parse the information it contained. I now value scope creep and keeping the amount of information to process to a manageable amount.

## Interview talking points

- **Why the rule nearly won.** Last year's giving explains most of next year's. The model finds fewer than one extra band giver a year over the rule. The real value came from measuring what a call adds.
- **How the randomized holdout removes officer bias.** Officers pick donors they expect to give. Comparing called and held-out nominees from the same shortlists cancels that out.
- **Why PR-AUC over ROC-AUC.** With a 1-in-820 base rate, a no-skill model has a PR-AUC of about 0.001. Our 0.198 is a real lift; a 0.93 ROC-AUC sounds better than it is.
- **The leak I caught.** The `responded` field looked like a strong predictor. It was computed from the same year's payments, so it restated the answer.
- **Where to stop calling.** We draw the line at name 520, the last donor who gave $600 to $1,199. It is not a cliff: each call past it still adds a little. With PBS Utah's real cost per call, the stop could be set on profit.
- **What I'd do with real data.** Re-fit both models on PBS Utah's records, run the set-aside experiment for two years, and add call cost to choose the cut-off on profit, not on gain alone.

## The notebooks

| Notebook | What it covers | Read it | Source |
|---|---|---|---|
| Exploratory Data Analysis | Nine tables: what one row is, how tables link, data quality traps, and what goes with giving $1,200 to $25,000. 84 numbered findings, each linked to its evidence. | [Rendered page](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-eda.html) · [HTML file](notebooks/eda.html) | [eda.qmd](notebooks/eda.qmd) |
| From Giving Trends to a Contact List | Model 1, Model 2, the FY2027 list, giving levels, business value, limits, and recommendations. Glossary and methods appendix. | [Rendered page](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-model-final.html) · [Read on GitHub](notebooks/model_final.md) | [model_final.qmd](notebooks/model_final.qmd) |

Both notebooks have a table of contents, folded code with comments, and a written reading of every chart. `model_final.md` is a code-free copy that GitHub shows directly.

## Data and reproducibility

- **No data here.** The course asks that project data stay off GitHub. `.gitignore` blocks data files.
- **The data is synthetic.** It is a teaching copy of a donor database, provided by the University of Utah MSBA program. Real PBS Utah results will differ, and accuracy will likely be lower.
- **To re-run the notebooks**, use the [group repo](https://github.com/kuan51/pbs-donor-prediction). Follow its setup steps to build the clean tables in `data/r/`, then render from the group repo's root:

  ```bash
  quarto render team/rex/eda.qmd
  quarto render team/rex/model_final.qmd
  ```

  Built with R 4.6 and Quarto. Packages: `tidyverse`, `knitr`, `caret`, `estimatr`, `sandwich`, `lmtest`, `marginaleffects`, `patchwork`, `ragg` and `pacman`. The final model notebook's Appendix C lists them with notes.

The dashboard uses no PBS logo or brand fonts. It is a student project and is not made or endorsed by PBS or PBS Utah.
