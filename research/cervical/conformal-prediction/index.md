---
layout: project
title: "Uncertainty & Model Reliability"
subtitle: "Conformal prediction and uncertainty quantification in cervical cancer screening"
category: "Cervical & Gynecologic AI"
status: "Published and ongoing research"
parent: /research/cervical/
---

## Understanding Uncertainty in Classification

Deep learning classification models typically assign probabilities
to a set of possible classes. However, a model's most probable
prediction is not necessarily a reliable one.

In cervical cancer screening, incorrect classifications can have
important clinical consequences. **Uncertainty quantification (UQ)**
provides additional information about the ambiguity and stability
of model predictions.

Our research investigates whether uncertainty estimates can help
identify unreliable classifications and reveal challenges in
cervical image interpretation.

## Conformal Prediction

Conformal prediction provides a framework for constructing
**sets of plausible classification labels**, rather than
returning only a single class.

For the cervical screening model studied here, the possible
labels are **Normal**, **Gray Zone**, and **Precancer+**.

A prediction set containing only one class is more specific,
while a set containing multiple classes indicates greater
ambiguity according to the conformal procedure.

Under standard exchangeability assumptions, conformal prediction
can provide a marginal coverage guarantee: across future
observations, prediction sets contain the correct label at
a specified target rate, such as 90%.

We investigate two conformal methods:

- **Least Ambiguous Set-Valued Classifier (LAC)**
- **Adaptive Prediction Sets (APS)**

We also compare these methods with uncertainty estimated
using Monte Carlo dropout.

---

## 1. Uncertainty and Classification Errors

One important question is whether a model's uncertainty
increases when its predictions are incorrect.

We analyzed conformal prediction-set lengths across
correct and incorrect classifications, including errors
involving the intermediate Gray Zone category.

<figure class="cervical-research-figure">
  <img
    src="{{ '/assets/images/cervical/unsure2024_confusion_matrices.png' | relative_url }}"
    alt="Heatmaps of average conformal prediction-set lengths by true and predicted cervical screening class, comparing LAC and APS."
    loading="lazy"
  >
  <figcaption>
    <strong>Conformal uncertainty across classification outcomes.</strong>
    Average prediction-set length for different combinations
    of true and predicted classes, using LAC (left) and
    APS (right). Larger values indicate less specific
    prediction sets. Uncertainty is generally greater
    for incorrect classifications, with particularly
    interesting behavior around the Gray Zone.
    Figure 1, Clark et al.
  </figcaption>
</figure>

For LAC, the average prediction-set length increased
from **1.78 for correct classifications to 2.38 for
incorrect classifications**.

These findings suggest that conformal prediction can
provide information about classification errors beyond
the model's most probable label.

However, the relationship varies across error types,
and uncertainty should not be interpreted as a guarantee
that an individual prediction is correct or incorrect.

---

## 2. Comparing Conformal Prediction and Monte Carlo Dropout

A second objective was to determine whether different
methods for estimating uncertainty identify similar
patterns of predictive ambiguity.

**Monte Carlo dropout** repeatedly evaluates a model
with dropout enabled, allowing variability across
stochastic predictions to be measured.

We compared this variability with conformal prediction-set
lengths to investigate whether the two approaches
produce related uncertainty estimates.

<figure class="cervical-research-figure">
  <img
    src="{{ '/assets/images/cervical/unsure2024_mc_vs_conformal.png' | relative_url }}"
    alt="Boxplots and uncertainty distributions comparing Monte Carlo dropout coefficient of variation with conformal prediction-set length for LAC and APS."
    loading="lazy"
  >
  <figcaption>
    <strong>Comparison of conformal and Monte Carlo uncertainty.</strong>
    Boxplots and estimated distributions show the relationship
    between conformal prediction-set length and the
    coefficient of variation obtained from repeated
    Monte Carlo dropout inference. LAC (top) exhibits
    a stronger positive association than APS (bottom).
    Spearman correlations are 0.58 and 0.17,
    respectively. Figure 2, Clark et al.
  </figcaption>
</figure>

We observed positive associations between the two
uncertainty estimates, particularly with LAC.

These results suggest that the methods capture some
related aspects of predictive ambiguity, although
their behavior differs.

Conformal prediction also offers a computational
advantage in some deployment settings: once calibrated,
prediction sets can be constructed without repeatedly
running stochastic inference.

---

## Research Significance

This work illustrates how uncertainty quantification
can help researchers investigate model errors, assess
ambiguous classification categories, and better
understand the reliability of cervical screening models.

The findings motivate further research into
uncertainty-aware classification, model generalizability,
and learning from limited labeled data.

## Publication

**Clark et al.** *Conformal Prediction and Monte Carlo
Inference for Addressing Uncertainty in Cervical Cancer
Screening.* MICCAI workshop proceedings, Lecture Notes
in Computer Science.

[Read the published paper](https://doi.org/10.1007/978-3-031-73158-7_19)

Further work on self-supervised learning and uncertainty
quantification will be incorporated following publication.
