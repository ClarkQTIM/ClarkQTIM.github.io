---
layout: project
title: "The Aging Wisely Project"
subtitle: "Statistical consulting on psychological factors associated with successful aging"
category: "Public Health · Healthy Aging"
status: "Graduate statistical consulting · 2022"
parent: "/research/public-health/"
---

## Overview

**How does one age wisely?**

This question motivated *The Aging Wisely Project*, an
interdisciplinary investigation conducted by Dr. Ben Green
and Scott Fisher into the psychological and developmental
characteristics associated with successful aging.

As part of my graduate training in statistics at the
University of Colorado Denver, I provided statistical
consulting for the project through **MATH 6330:
Statistical Consulting** in Spring 2022.

My analysis investigated relationships among psychological
factors, compared alternative statistical models, and
identified characteristics associated with the investigators'
overall assessments of successful aging.

The consulting work subsequently contributed to the
research presented in the book *The Aging Wisely Project:
Forging Your Best Self in Life's Ultimate Stage*.

---

## Research Data

The investigators conducted approximately two-hour
interviews with **52 adults between 68 and 95 years old**.

Participants were assessed on **28 psychological,
developmental, and behavioral factors**, generally
using ordinal rating scales.

These factors included:

- Ego integrity
- Gratitude and resilience
- Purpose and meaning
- Self-acceptance and self-esteem
- Connection and control
- Generativity
- Mood and narrative coherence
- Cognitive and social engagement

Two principal outcomes were examined.

**Global Clinical Impression (GCI)** represented the
investigators' overall assessment of successful aging.

**Composite Meta-Factor Score** summarized five
higher-level psychological factors.

The central statistical question was which individual
factors, or combinations of factors, were most strongly
associated with these assessments.

---

## Statistical Methodology

The analysis combined several complementary approaches.

### Correlation Analysis

Because many of the psychological assessments were
ordinal, I used **Spearman's rank correlation** to
investigate relationships between variables.

For ranked observations, Spearman's coefficient can
be expressed as

$$
\rho_s =
\operatorname{Corr}
\left(
\operatorname{rank}(X),
\operatorname{rank}(Y)
\right).
$$

This allowed the investigation of monotonic associations
without requiring a linear relationship between the
original rating scales.

### Multiple Regression and Model Selection

To investigate combinations of factors associated with
the investigators' overall scores, I fitted multiple
linear regression models of the form

$$
Y_i =
\beta_0 +
\sum_{j=1}^{p}\beta_j X_{ij}
+\varepsilon_i.
$$

The analyses included some specifications without
an intercept.

With 28 potential predictors and only 52 participants,
examining every possible combination of predictors
would be computationally expensive and statistically
challenging.

I therefore used **forward stepwise selection based
on Akaike's Information Criterion (AIC)**, along with
more exhaustive subset comparisons for smaller
candidate sets.

The AIC criterion balances model fit and complexity:

$$
\mathrm{AIC} =
2k-2\log(\widehat L),
$$

where \(k\) is the number of estimated model parameters
and \(\widehat L\) is the maximized likelihood.

Model assessment also involved residual diagnostics,
examination of influential observations, and comparisons
between more parsimonious specifications.

### Exploratory Clustering

I additionally investigated whether participants could
be grouped according to their psychological scores.

This involved principal component analysis (PCA),
K-means clustering, and silhouette-based comparisons
of candidate cluster counts.

These analyses provided a complementary perspective
to regression, although the data did not exhibit
uniformly well-separated clusters.

---

## Principal Findings

### Ego Integrity and Overall Clinical Impression

**Ego integrity** exhibited one of the strongest
associations with the investigators' overall assessment
of successful aging.

The reported Spearman correlation between ego integrity
and Global Clinical Impression was approximately

$$
\rho_s \approx 0.92.
$$

Ego integrity also appeared repeatedly in the
regression models selected across different
sets of candidate predictors.

This was an association between investigator-rated
constructs, not evidence of a causal effect.

### Parsimonious Regression Models

One selected three-factor model for Global Clinical
Impression included:

1. Ego Integrity
2. Gratitude
3. Connection

A four-factor alternative also included Resilience.

These models illustrated how a relatively small
number of variables could summarize much of the
variation in the investigators' ratings within
the study sample.

An additional subset analysis revealed an important
limitation of greedy variable selection.

Searching combinations of five selected candidate
predictors uncovered a different three-factor model
containing **Ego Integrity, Connection, and Resilience**
that fit slightly better than the three-factor model
identified through forward selection.

This demonstrated that forward stepwise selection
does not guarantee a globally optimal predictor subset.

### Connections Between Psychological Constructs

The Composite Meta-Factor Score was also strongly
associated with Global Clinical Impression, with
a reported correlation of approximately

$$
\rho_s \approx 0.83.
$$

Among the Elder Identity Revision factors,
Connection and Control emerged as notable correlates
of Global Clinical Impression.

The clustering analyses sometimes identified similar
patterns, but their results were treated as exploratory
rather than definitive.

---

## Methodological Considerations

Several aspects of the project were important
when interpreting the results.

**Sample size and representativeness.**
The study contained 52 participants, predominantly
recruited from a limited set of geographic locations
and institutional settings.

**Subjective assessment.**
The outcomes and explanatory variables relied
on investigator ratings, so associations may
partly reflect shared assessment criteria.

**Correlated predictors.**
Many psychological factors were strongly associated,
making coefficient interpretation and variable
selection more difficult.

**Model selection and goodness of fit.**
The reported models were fitted and selected using
the available observations. Some specifications
used uncentered R-squared, which should not be
interpreted as directly comparable to conventional
centered R-squared or out-of-sample predictive accuracy.

**Exploratory inference.**
The combination of many candidate factors, model
selection, and a relatively small sample limits
the strength of confirmatory conclusions.

The study's principal value was therefore in
identifying promising relationships and translating
exploratory statistical evidence into a form
useful to the investigators.

---

## Research Impact and Publication

The statistical consulting contributed to the
research underlying *The Aging Wisely Project:
Forging Your Best Self in Life's Ultimate Stage*,
by Ben Green and Scott Fisher.

The project illustrates how statistical modeling can
support interdisciplinary scholarship by evaluating
research hypotheses, identifying relationships,
and communicating methodological limitations.

My role was statistical analysis and consulting;
the book was authored by Green and Fisher.

[Explore The Aging Wisely Project](https://theagingwiselyproject.com/)

## Original Analysis and Code

The original consulting materials, Python analysis,
and regression results are available in the
public GitHub repository.

[View the Aging Wisely GitHub repository](https://github.com/ClarkQTIM/Aging-Wisely-Project)
