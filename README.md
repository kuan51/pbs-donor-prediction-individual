<div align="center">

# 📺 Finding PBS Utah's next mid-level donors

**My individual work on the PBS Utah donor prediction capstone**<br>Rex Linder · IS 6813 MSBA Capstone · Group 4 · University of Utah · Fall 2026

![Quarto](https://img.shields.io/badge/Quarto-notebooks-2E4FA0?style=flat) ![R](https://img.shields.io/badge/R-4.6-276DC3?style=flat) ![model](https://img.shields.io/badge/model-logistic%20regression-1F3A80?style=flat) ![data](https://img.shields.io/badge/data-synthetic-F2A900?style=flat) ![license](https://img.shields.io/badge/license-GPL--3.0-6C757D?style=flat)

### [📊 Dashboard](https://kuan51.github.io/pbs-donor-prediction/dashboard.html) · [🔎 EDA notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-eda.html) · [📈 Final model notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-model-final.html) · [👥 Group repo](https://github.com/kuan51/pbs-donor-prediction)

</div>

<a href="https://kuan51.github.io/pbs-donor-prediction/dashboard.html"><img src="docs/readme/dashboard.png" alt="The dashboard's Gain page: the first 520 calls add about 67 upgrades"></a>

> **Elevator pitch.** PBS Utah lost about $2.2 million a year in federal grants. To replace some of it, the station needs more donors who give $1,200 to $25,000 a year. I built two models on PBS Utah's synthetic donor data. The first ranks 38,221 small donors by their chance of moving up. The second measures what a gift officer's call adds, using a randomized holdout. Together they say who to call and where to stop: calling the top 520 names is expected to add about 67 mid-level donors and about $96,400 in credited giving in one year. We hand PBS Utah a repeatable experiment to confirm that on its own records.

## 🎯 Business problem and objective

Public stations lost their federal support in 2025. Congress rescinded the Corporation for Public Broadcasting's funding in July 2025. For PBS Utah that meant about $2.2 million a year in federal grants.

PBS Utah has two donor groups it handles well. The University of Utah courts the $25,000-plus donors. The station also receives many small gifts. The gap is in the middle: donors who give **$1,200 to $25,000 a year**. We call this range "the band."

Joining the band is rare. Only about 1 in 820 people who gave under $1,200 reach it the next year. Gift officers have limited time, so they need to know who to call.

**Objective:** give PBS Utah a ranked list of who is most likely to join the band next year, what a call adds, and how far down the list to go.

## 🧩 Our group's solution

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

## 🙋 My contribution

- **Team repo and conventions.** I created the team repo and set up the conventions for how we work with the data.
- **Exploratory data analysis.** I did the [EDA](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-eda.html) that shaped the group's final plan.
- **Both models.** I conceived Model 1 and Model 2 as a way to estimate the uplift from contacting donors, and built them in the [final model notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-model-final.html).
- **The dashboard.** I built the [Quarto dashboard](https://kuan51.github.io/pbs-donor-prediction/), hosted on GitHub Pages, to go with the group repo.
- **The presentation.** I worked with my team on the slide deck we presented to PBS Utah.

## 💰 Business value

| What | Result (synthetic data) |
|---|---|
| Model 1 vs a random list | The top 149 names a year found 272 of 438 future band givers over 15 test years. A random list would find about 3. |
| Model 1 vs the simple rule | PR-AUC 0.198 vs 0.150. ROC-AUC 0.928 vs 0.918. The model's edge in names found is small: 12 more in 15 years. |
| What a call adds | Called nominees reached the band 4.1 times the odds of held-out ones (range 1.9 to 8.8). The gap was largest for donors giving $600 to $1,199: 28% vs 9%. |
| Calling the top 520 names | About 67 extra band givers next year: about 101 with calls vs 34 without. |
| Dollar value | About $96,400 in credited giving, $28,500 of it the donors' own money. One year, before the cost of calls. |
| Against the funding loss | About 4% of the $2.2 million in lost federal grants. It helps, but it does not replace the lost grants. |

<p align="center">
  <img src="notebooks/model_final_figures/fig-added-curve-1.png" width="640"
       alt="Line chart of band givers that calls are expected to add, by how far down the list officers go. The gain rises fast and flattens after a few hundred names.">
</p>

<p align="center"><em>The gain from calls flattens after a few hundred names. We set the cut-off at name 520, the last donor who gave $600 to $1,199.</em></p>

**Why it matters beyond the dollars:**

- Officers spend their limited calls where a call changes the outcome, not on donors who would upgrade anyway.
- The 520 cut-off is backed by data, not habit.
- The set-aside experiment turns a one-time model into a yearly learning loop. Each year narrows the range on what a call is worth.

**Caveats we state up front.** The officer trial in this data was invented for teaching. If calls only change *who* upgrades rather than *how many*, the added figures above do not hold. Most band givers reach the band through credits, such as donor-advised funds, so the credited dollars are not all new money.

## 🧗 Difficulties we hit

1. **The synthetic data had traps.** Some payment rows were copies, a 2021 system change made payment counts jump, and a `responded` field was computed from the outcome itself. Each one would have broken a model without any error. We caught them in EDA and confirmed the copies with the data's author.
2. **The target is rare.** About 1 in 820 donors cross into the band each year. Accuracy means little on a target this rare, and ROC-AUC can look strong even when the top of the list is mostly misses. We made PR-AUC our lead metric instead.
3. **A simple rule nearly matched the model.** Sorting by last year's giving found almost as many band givers as logistic regression. We reported that and moved the project's focus to what a call adds.
4. **The trial was small.** Only 8 held-out nominees reached the band. That makes the range on the call effect wide (odds ratio 1.9 to 8.8). Only more trial years can narrow it. That is why we recommend the experiment.
5. **Prediction is not cause.** Our first uplift attempt used past solicitation records. Our professor pointed out that officers chose whom to ask, so that history can't show what a call causes. We dropped it and relied on the randomized holdout.
6. **The funding figure.** Early documents used a $230,000 loss with no source. We replaced it with the $2.2 million in federal grants from public audited statements.
7. **Telling the story.** Several rounds of feedback moved us from "here is a model" to "here is a method PBS Utah can run." Each round cut text and sharpened the one number per slide.

## 💡 What I learned

- **How to design an experiment that proves business value.** A model alone can't show what a call is worth. A test with a random set-aside can.
- **Why to compare a simple rule with a machine learning model.** The rule set the bar, and the comparison is how I justified the model's business value.
- **The difference between prediction and cause.** "Who will upgrade" and "who upgrades because we called" produce similar lists here, but they measure different things. Knowing what statistical evidence each one needs was key to designing the experiment.
- **How much the success metric matters.** We started with ROC-AUC. As we went deeper, it became clear that was the wrong choice. PR-AUC was a better judge because it measures how many names at the top of the list are real upgraders.
- **EDA is most of the work.** I kept exploring the data well into the modeling phase, because I understood the project better and had new questions. EDA is where I came to understand the business problem.
- **Condensing is a skill.** I found it hard to turn a large amount of analysis into something my team and PBS Utah could follow. Breaking it into small, clear pieces takes real effort.
- **AI tools speed up the work, not the understanding.** I could produce large amounts of analysis, but at some point I was overwhelmed trying to understand it all. I now guard against scope creep and keep the amount of information to a size I can digest.

## 🎤 Interview talking points

<details>
<summary><b>Six things I'd discuss in an interview</b></summary>

- **Why the rule nearly won.** Last year's giving explains most of next year's. The model finds fewer than one extra band giver a year over the rule. Most of the project's value came from measuring what a call adds.
- **How the randomized holdout removes officer bias.** Officers pick donors they expect to give. Comparing called and held-out nominees from the same shortlists cancels that out.
- **Why PR-AUC over ROC-AUC.** With a 1-in-820 base rate, a no-skill model has a PR-AUC of about 0.001. Our 0.198 is a real lift. A 0.93 ROC-AUC sounds better than it is.
- **The leak I caught.** The `responded` field looked like a strong predictor. It was computed from the same year's payments, so it restated the answer.
- **Where to stop calling.** We set the cut-off at name 520, the last donor who gave $600 to $1,199. It is not a cliff: each call past it still adds a little. With PBS Utah's real cost per call, the stop could be set on profit.
- **What I'd do with real data.** Re-fit both models on PBS Utah's records, run the set-aside experiment for two years, and add call cost to choose the cut-off on profit, not on gain alone.

</details>

## 📓 The notebooks

| Notebook | What it covers | Read it | Source |
|---|---|---|---|
| Exploratory Data Analysis | Nine tables: what one row is, how tables link, data quality traps, and what goes with giving $1,200 to $25,000. 84 numbered findings, each linked to its evidence. | [Rendered page](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-eda.html) · [HTML file](notebooks/eda.html) | [eda.qmd](notebooks/eda.qmd) |
| From Giving Trends to a Contact List | Model 1, Model 2, the FY2027 list, giving levels, business value, limits, and recommendations. Glossary and methods appendix. | [Rendered page](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/rex-model-final.html) · [Read on GitHub](notebooks/model_final.md) | [model_final.qmd](notebooks/model_final.qmd) |

Both notebooks have a table of contents, folded code with comments, and a written reading of every chart. `model_final.md` is a code-free copy that GitHub shows directly.

## 🔒 Data and reproducibility

<details>
<summary><b>Where the data is, and how to re-run the notebooks</b></summary>

- **No data here.** The course asks that project data stay off GitHub. `.gitignore` blocks data files.
- **The data is synthetic.** It is a teaching copy of a donor database, provided by the University of Utah MSBA program. Real PBS Utah results will differ, and accuracy will likely be lower.
- **To re-run the notebooks**, use the [group repo](https://github.com/kuan51/pbs-donor-prediction). Follow its setup steps to build the clean tables in `data/r/`, then render from the group repo's root:

  ```bash
  quarto render team/rex/eda.qmd
  quarto render team/rex/model_final.qmd
  ```

  Built with R 4.6 and Quarto. Packages: `tidyverse`, `knitr`, `caret`, `estimatr`, `sandwich`, `lmtest`, `marginaleffects`, `patchwork`, `ragg` and `pacman`. The final model notebook's Appendix C lists them with notes.

The dashboard uses no PBS logo or brand fonts. It is a student project and is not made or endorsed by PBS or PBS Utah.

</details>

> [!NOTE]
> All data in this project is synthetic: a teaching copy, not PBS Utah's real donor file. This repo holds none of it. Not made or endorsed by PBS or PBS Utah.
