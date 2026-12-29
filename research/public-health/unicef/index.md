---
layout: project
title: "Empowering Women in the Fight Against HIV"
subtitle: "An applied regression analysis of women's empowerment and adolescent HIV prevalence"
category: "Public Health · Applied Statistics"
status: "Graduate applied statistics project"
parent: "/research/public-health/"
---

## Overview

This graduate research project investigated relationships
between women's empowerment, social conditions, and
adolescent HIV prevalence across sub-Saharan African countries.

Using data from UNICEF's *State of the World's Children 2019*,
I explored whether indicators of educational attainment,
reproductive autonomy, and gender-related social conditions
could help explain differences in adolescent HIV prevalence.

The project was completed as part of **MATH 5387:
Applied Regression Analysis**.

The objective was exploratory: to investigate statistical
associations and develop an interpretable regression model,
rather than to establish causal relationships.

---

## Data and Research Questions

The analysis focused on country-level data from
sub-Saharan Africa.

Potential explanatory variables included:

- Adolescent birth rates
- Female educational attainment
- Female child marriage
- Intimate partner violence
- Attitudes toward domestic violence
- Family planning satisfaction
- Urbanization and related demographic indicators

The primary response variable was adolescent HIV prevalence.

The broader analysis also considered childhood mortality
and related public-health outcomes.

The central question was whether selected measures of
women's empowerment and social conditions were associated
with variation in adolescent HIV prevalence.

---

## Statistical Methodology

The project used **multiple linear regression** to
investigate relationships between adolescent HIV prevalence
and candidate explanatory variables.

The modeling process included exploratory data analysis,
variable selection, evaluation of multicollinearity,
response transformations, and regression diagnostics.

Model-selection criteria included Akaike's Information
Criterion (AIC), Bayesian Information Criterion (BIC),
Mallows' Cp, and adjusted R-squared.

After examining the candidate predictors and regression
diagnostics, the final model used a log-transformed
response with three explanatory variables:

$$
\log(Y_i)
=
\beta_0
+
\beta_1 B_i
+
\beta_2 D_i
+
\beta_3 F_i
+
\varepsilon_i.
$$

Here:

- **Y** represents adolescent HIV prevalence.
- **B** represents the adolescent birth rate.
- **D** represents the percentage of women reporting
  that wife beating is justified.
- **F** represents family planning satisfaction.

The subscript i indexes countries.

Log-transforming the response allows coefficients
to be interpreted as multiplicative associations
with the modeled prevalence.

---

## Fitted Model

The final fitted equation reported in the original
project was:

$$
\begin{aligned}
\log(\widehat{Y}_i)
={}& -3.974014 \\
&+ 0.013354 B_i \\
&- 0.006902 D_i \\
&+ 0.051221 F_i.
\end{aligned}
$$

For a one-unit increase in a predictor, holding
the other predictors fixed, the corresponding
multiplicative change in fitted prevalence is:

$$
\exp(\beta_j).
$$

Equivalently, the estimated percentage change is:

$$
100\left(\exp(\beta_j)-1\right)\%.
$$

The fitted associations were:

| Predictor | Coefficient | Approximate change in fitted prevalence |
|:--|--:|--:|
| Adolescent birth rate | +0.013354 | +1.34% |
| Justification of wife beating | -0.006902 | -0.69% |
| Family planning satisfaction | +0.051221 | +5.25% |

The adolescent birth rate is measured in births per
1,000 adolescent women; the other two predictors are
expressed as percentages. Changes in the fitted response
are relative, not changes in HIV prevalence measured
in percentage points.

These estimates describe **conditional associations**
within the fitted model, not causal effects.

---

## Interpretation of the Findings

### Adolescent Birth Rate

Higher adolescent birth rates were associated with
higher fitted adolescent HIV prevalence, conditional
on the other predictors in the model.

This finding motivated further consideration of how
early childbearing, educational opportunities, and
reproductive autonomy relate to adolescent health.

However, the regression alone cannot determine
whether changes in adolescent birth rates cause
changes in HIV prevalence.

### Attitudes Toward Domestic Violence

The coefficient associated with justification of
wife beating was negative in the final fitted model.

This result should not be interpreted as evidence
that such attitudes protect against HIV.

The original analysis identified uncertainty around
this estimate, and its interpretation is complicated
by possible confounding, correlated social indicators,
and limitations of the country-level data.

### Family Planning Satisfaction

The positive coefficient for family planning
satisfaction was an unexpected result.

One possible explanation considered in the project
was that differences in healthcare access,
HIV testing, and case detection might affect
observed prevalence across countries.

This remains a hypothesis rather than an
explanation established by the regression analysis.

The finding illustrates how observational
associations can be difficult to interpret
without additional information about the
underlying social and healthcare systems.

---

## Limitations and Lessons Learned

Several statistical and substantive limitations
are important when interpreting these results.

**Observational data.**
Country-level associations do not establish causal
relationships between women's empowerment and HIV.

**Ecological inference.**
Relationships estimated across countries cannot
automatically be interpreted as relationships
between individual women.

**Model specification.**
The final results depend on variable selection,
functional form, and the set of available predictors.

**Statistical uncertainty.**
The original analysis identified diagnostic and
structural issues affecting confidence in the
reported intervals and estimated relationships.

**Data limitations.**
Differences in data collection, measurement,
and reporting across countries may influence
the observed associations.

Ultimately, this project was an exercise in
connecting statistical methodology with
substantive public-health questions.

It reinforced the importance of model diagnostics,
careful interpretation, and distinguishing
statistical association from causal explanation.

---

## Original Research and Code

The complete graduate project, including its R-based
statistical analysis and supporting materials,
is available on GitHub.

[View the full project repository](https://github.com/ClarkQTIM/Empowering-Women-in-the-Fight-Against-HIV)

**Data source:** UNICEF,
*The State of the World's Children 2019*,
statistical tables.

[UNICEF dataset](https://data.unicef.org/resources/dataset/sowc-2019-statistical-tables/)
