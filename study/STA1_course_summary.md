# STA1 — Course summary for the oral exam

★ = high priority (my judgement: it is reused in later sessions or sits at the core of an assignment).

## The exam

- 20 minutes, oral, no aids, 7-point scale, one overall grade.
- Starts from **one of your six assignments**, then discusses the group project.
- Be ready to: explain the engineering question, justify the method and its assumptions, interpret output in context, discuss limitations, and relate the assignment to the project.

---

## The big picture

Describe data → model uncertainty (probability) → understand how samples vary → infer (estimate, test) → compare and model → report.

Every test has the same shape:

    test statistic = (estimate − null value) / standard error      (signal / noise)

Every test answer has the same five steps: **H0 and H1 → α → test statistic → p-value and decision → conclusion in context.**

---

## 1. Data and descriptive statistics (Assignment 1)

| Concept | Meaning |
|---|---|
| Population / sample | everything of interest / what was observed |
| Parameter / statistic | number describing the population (μ, σ, p) / the sample (x̄, s, p̂) |
| Variable types | categorical; quantitative discrete or continuous |
| Mean / median / mode | uses all values, sensitive to extremes / middle value, resistant / most frequent |
| Sample variance ★ | s² = Σ(xᵢ − x̄)² / (n − 1) |
| IQR | Q3 − Q1, the middle 50% |
| Outlier fences ★ | Q1 − 1.5·IQR and Q3 + 1.5·IQR |

- **Plots:** histogram (shape of one variable), boxplot (compare groups), run plot (drift over order), scatterplot (relationship).
- **Boxplot:** box = Q1 to Q3, line = median, whiskers = most extreme observations inside the fences, points = potential outliers.
- **Skew** is named after the long tail. Right skew usually gives mean > median.
- A flagged outlier is investigated, **not** automatically deleted.
- Describing a sample is not a claim about the population. Association is not causation.

## 2. Probability (Assignment 1) ★

| Rule | Formula |
|---|---|
| Complement | P(Aᶜ) = 1 − P(A) |
| Addition | P(A∪B) = P(A) + P(B) − P(A∩B) |
| Conditional | P(A\|B) = P(A∩B) / P(B) |
| Multiplication | P(A∩B) = P(A\|B)·P(B) |
| Total probability | P(A) = P(A\|B)P(B) + P(A\|Bᶜ)P(Bᶜ) |
| Bayes | P(B\|A) = P(A\|B)P(B) / P(A) |
| Independence | P(A∩B) = P(A)·P(B), equivalently P(A\|B) = P(A) |

- **Mutually exclusive** (P(A∩B) = 0) is not **independent**. Two exclusive events with positive probability are always dependent.
- **P(A|B) ≠ P(B|A).**
- **Base-rate / false-positive paradox:** disease 1 in 10,000, 2% false positives, 1% false negatives → P(disease | positive) ≈ 0.49%.
- Know a priori vs a posteriori probability, contingency tables and probability trees.

## 3. Discrete random variables (Assignment 2)

- **Random variable** X (before observing) vs observed value x.
- **PMF** p(x) = P(X = x): non-negative, sums to 1. **CDF** F(x) = P(X ≤ x).
- P(a ≤ X ≤ b) = F(b) − F(a − 1) for integers.
- E[X] = Σ x·p(x). Var(X) = E[X²] − (E[X])². SD = √Var.

| Model | Use | PMF | Mean / variance |
|---|---|---|---|
| Bernoulli(p) | one success/failure trial | p or 1 − p | p / p(1−p) |
| Binomial(n, p) ★ | successes in n trials | C(n,k) pᵏ(1−p)ⁿ⁻ᵏ | np / np(1−p) |
| Poisson(λ) ★ | events per time or area | e^(−λ) λᵏ / k! | λ / λ |

- **Binomial conditions:** fixed n, two outcomes, constant p, independent trials. Drawing cards without replacement breaks them.
- **Poisson:** stable rate, independent events. Scale λ with the interval (4 per hour → λ = 2 per 30 min).
- Python: `binom.pmf / cdf / sf`, `poisson.pmf / sf`. **P(X ≥ 5) = sf(4).**

## 4. Continuous distributions (Assignment 2)

- **PDF:** probability is area; P(X = x) = 0. **CDF** F(x), **SF** 1 − F(x), **PPF** = quantile (inverse CDF).

| Model | Key facts | SciPy |
|---|---|---|
| Uniform(a, b) | constant density 1/(b−a); mean (a+b)/2; var (b−a)²/12 | `uniform(loc=a, scale=b-a)` |
| Normal(μ, σ²) ★ | symmetric; 68–95–99.7 rule; z = (x − μ)/σ | `norm(loc=mu, scale=sigma)` |
| Exponential(λ) ★ | waiting times; mean 1/λ; var 1/λ²; median ln2/λ; P(T > t) = e^(−λt) | `expon(scale=1/rate)` |

- **Memoryless:** P(T > s+t | T > s) = P(T > t). Means constant failure rate (no ageing).
- **Poisson–exponential link:** "wait more than t" is the same event as "zero events in time t".
- **QQ-plot:** points near a line support the model; curve = skew; S-shape = tail problem. It is a diagnostic, not proof.
- Model probability (from the fitted curve) ≠ empirical proportion (counted in data).

## 5. Sampling distributions and the CLT (Assignment 3) ★★

- A statistic is random; its distribution over repeated samples is the **sampling distribution**.
- E[X̄] = μ. **SE(X̄) = σ/√n.** To halve the SE you need 4 times the data.
- **SD** describes individual observations; **SE** describes the estimate.
- Normal population → X̄ is exactly normal: X̄ ~ N(μ, σ²/n).
- **CLT:** for independent observations with finite variance and large n, X̄ is approximately normal whatever the population shape.
- CLT does **not** make individual data normal and does not fix bias or dependence.
- **Sum:** T = ΣXᵢ is approximately N(nμ, nσ²).
- **Proportion:** p̂ is a mean of 0/1 values; SE = √(p(1−p)/n).
- **Law of large numbers:** the running mean settles at μ (one growing sample). The sampling distribution is about many samples.
- Unknown σ → use s → **t distribution** with n − 1 df. Sample-size answers are always **rounded up**.

## 6. Estimation and confidence intervals (Assignment 3) ★★

    interval = estimate ± critical value × SE

| Case | Interval |
|---|---|
| Mean, σ known | x̄ ± z·σ/√n (z = 1.96 for 95%) |
| Mean, σ unknown ★ | x̄ ± t(n−1)·s/√n |
| Proportion | **Wilson** (preferred); Wald p̂ ± z√(p̂(1−p̂)/n) behaves badly for small n or p near 0 or 1 |

- **Meaning of 95%:** in repeated sampling, 95% of intervals built this way contain the true value. It is *not* "95% probability that μ is in this interval".
- Higher confidence → wider. Larger n → narrower.
- Sample size: n = (z·s/E)² for a mean; n = z²·p(1−p)/E² for a proportion (p = 0.5 is the conservative choice).
- Estimator (rule) vs estimate (number); bias vs precision.
- **Bootstrap:** resample with replacement, take percentiles. It cannot repair a bad or dependent sample.
- Python: `stats.t.interval`, `proportion_confint(..., method="wilson")`.

## 7. Hypothesis testing, one sample (Assignment 4) ★★★

- **H0** = status quo, **H1** = what you seek evidence for. Choose direction and α **before** seeing data.
- **p-value:** probability, assuming H0 and the model are true, of a result at least as extreme as observed. **Not** P(H0 | data).
- p ≤ α → reject H0. Otherwise **fail to reject** (never "accept").

| | H0 true | H0 false |
|---|---|---|
| Fail to reject | correct (1 − α) | Type II error (β) |
| Reject | Type I error (α) | correct: **power** = 1 − β |

- Power increases with larger effect, larger n, larger α, and smaller variability.
- Mean: t = (x̄ − μ0)/(s/√n), df = n − 1 (z if σ is known).
- Proportion: exact binomial test, or z = (p̂ − p0)/√(p0(1−p0)/n) when np0 ≥ 10 and n(1−p0) ≥ 10.
- **Test–interval duality:** a two-sided test at 5% rejects exactly when μ0 is outside the 95% t interval.
- Normality: QQ-plot and Shapiro–Wilk.
- **Statistical significance ≠ practical importance.**
- Python: `ttest_1samp`, `binomtest`, `shapiro`.

## 8. Comparing two groups (Assignment 4) ★★★

**Design first:** different units = independent; same unit measured twice or matched = paired.

| Design | Method | Key formula |
|---|---|---|
| Two independent means | **Welch t** (default) | SE = √(s1²/n1 + s2²/n2), approximate df |
| Paired | one-sample t on D = X − Y | t = D̄/(s_D/√n), df = pairs − 1 |
| Two proportions: **test** | z with **pooled** p̂ | SE = √(p̂(1−p̂)(1/n1 + 1/n2)) |
| Two proportions: **interval** | **separate** variances | SE = √(p̂1(1−p̂1)/n1 + p̂2(1−p̂2)/n2) |

- Pooled t assumes equal variances; do not use a variance pre-test to choose.
- Pairing removes between-unit variation. Check normality of the **differences**.
- Fix the comparison order before looking at the data.
- Random **sampling** → generalise. Random **assignment** → causal claim.
- Python: `ttest_ind(..., equal_var=False)`, `ttest_rel`.

## 9. One-way ANOVA (Assignment 5) ★★

- One quantitative response, one factor with 3+ levels. H0: all means equal. H1: **at least one** differs.
- Why not many t-tests: the family-wise Type I error grows.
- Model: Xij = μi + εij, with independent N(0, σ²) errors.
- SS_total = SS_between + SS_within. F = MS_between / MS_within, df = (k−1, N−k). Only large F counts against H0.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Between | 28.667 | 2 | 14.333 | 14.33 |
| Within | 9.000 | 9 | 1.000 | |
| Total | 37.667 | 11 | | |

(Supplier example: p = 0.0016.)

- **Assumptions:** independence (from design), normal **residuals** (QQ-plot, not raw pooled data), common variance (group SDs, residuals vs fitted).
- Unequal variances → **Welch ANOVA** (follow-up: Games–Howell, not ordinary Tukey).
- **Tukey HSD:** which pairs differ, controlling family-wise error.
- **η² = SS_between / SS_total** (0.76 in the example): size, not causation.
- Not significant ≠ equal.
- Python: `ols` + `anova_lm`, `pairwise_tukeyhsd`, `anova_oneway`.

## 10. Simple linear regression (Assignment 5) ★★

- Model: Y = β0 + β1·x + ε. The line describes the **mean** of Y at x.
- Least squares minimises Σ residual². β̂1 = Sxy/Sxx, β̂0 = ȳ − β̂1·x̄.
- **Slope:** change in mean y per unit of x, always with units. **Intercept:** mean at x = 0, often meaningless.
- **R²** = explained share of variation; **r** = direction and linear strength; R² = r² in simple regression.
- High R² does not prove the model is right. r ≈ 0 does not exclude a curved relationship.
- Slope test: H0: β1 = 0, t = β̂1/SE, df = n − 2; F = t².
- **Assumptions:** linearity, independence, constant spread, normal residuals. Check residuals vs fitted (curve, funnel), vs run order (drift), QQ-plot.
- **Outlier** (large residual), **leverage** (extreme x), **influential** (changes the line; Cook's distance).
- **Confidence interval** = mean response at x0. **Prediction interval** = one new observation, always wider (the extra "1+"). Both widen away from x̄.
- No **extrapolation**. Causation needs a controlled, randomised experiment.
- Server example: ŷ = 10.13 + 0.416·load; R² = 0.847; at 70% load CI [37.6, 40.9] vs PI [30.7, 47.8] kWh.
- Python: `sm.OLS`, `get_prediction`, `get_influence`.

## 11. Categorical data and chi-square (Assignment 6) ★★

    χ² = Σ (O − E)² / E        (counts, never percentages)

| Test | Design | Expected count | df |
|---|---|---|---|
| Goodness of fit | one variable vs given probabilities | n·p | k − 1 |
| Fitted model (e.g. Poisson) | parameters estimated from the data | n·p̂ | k − 1 − m |
| **Independence** | **one** sample, two variables | row·column / n | (r−1)(c−1) |
| **Homogeneity** | **separate** samples per group | row·column / n | (r−1)(c−1) |

- Guideline: all **expected** counts ≥ 5.
- Where is the difference: row percentages; Pearson residual (O−E)/√E; adjusted residual (about |d| > 2 stands out). Residuals locate; they are not new tests.
- Size: **Cramér's V** = √(χ² / (n·min(r−1, c−1))). A small p can come with a modest V.
- Small counts: pool only if meaningful and not chosen to get significance; Monte Carlo permutation; **Fisher's exact** for a sparse 2×2.
- Python: `chisquare`, `chi2_contingency`, `fisher_exact`.

## 12. Integrated analysis (project) ★★

Seven steps (textbook 12.6):

1. Objective, population, unit, primary question.
2. How data were sampled, assigned, paired or grouped.
3. Sample sizes, missing values, exclusions, descriptives and plots.
4. Method, justification, comparison direction, assumptions.
5. Estimates, confidence intervals, statistic, df, p-value.
6. Magnitude, uncertainty, diagnostics, practical meaning.
7. Recommendation, specific limitations, further evidence needed.

- **Confirmatory** (planned) vs **exploratory** (found after looking) analysis.
- The project needs 3 methods from 3 different sessions, answering one objective.

---

## Which method? ★★★

| Question | Data | Method |
|---|---|---|
| One mean vs target | quantitative | one-sample t (CI) |
| One proportion vs target | binary | exact binomial / z (Wilson CI) |
| Two means, different units | quantitative | Welch t |
| Two means, same units | paired | paired t |
| Two proportions | binary | two-proportion z |
| 3+ means | quantitative + factor | ANOVA → Tukey |
| y explained by numeric x | two quantitative | linear regression |
| One categorical vs model | counts | goodness of fit |
| Two categorical | counts table | independence / homogeneity |
| Sparse 2×2 | counts | Fisher |

## Sentences to avoid at the exam

| Wrong | Right |
|---|---|
| "p is the probability H0 is true" | "assuming H0, the probability of a result this extreme or more" |
| "We accept H0" | "We fail to reject H0" |
| "95% chance μ is in this interval" | "the method captures μ in 95% of repeated samples" |
| "Significant, so important" | "significant; now compare the size with a practical threshold" |
| "The data are normal because n is large" | "the sample **mean** is approximately normal" |
| "Not significant, so the groups are equal" | "no difference was established" |
| "High R², so x causes y" | "association; causation depends on the design" |

## Sources

- Lecture 1 PowerPoint (22 slides).
- Session notes PDFs for sessions 2–11 (text extraction; handwriting is partly unreadable).
- Textbook: Chapter 12 and part of Chapter 7; assignment briefs 1–6.
- Not covered: lecture recordings, and the other textbook chapters in full.
