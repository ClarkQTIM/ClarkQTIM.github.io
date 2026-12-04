---
layout: project
title: "Automating Detection of Acetowhite Lesions"
subtitle: "Learning from the temporal behavior of cervical regions"
category: "Cervical & Gynecologic AI"
status: "Published research"
parent: /research/cervical/
---

## Overview

During colposcopy, dilute acetic acid is applied to the cervix,
producing a transient visual response known as **acetowhitening**.
These changes can help clinicians identify regions that may warrant
further examination or biopsy.

However, acetowhitening is not a static phenomenon. Cervical
regions can brighten and fade over time, and different clinicians
may disagree about which regions represent lesions.

This project investigates whether the **temporal behavior of
cervical regions** can be used to automatically generate spatial
annotations resembling those produced by expert colposcopists.

The study used 17-frame image sequences from 238 examinations,
with lesion annotations supplied by five expert reviewers.

---

## 1. Why Temporal Information Matters

Rather than analyzing only a single cervical image, we examine
how local image intensity evolves following acetic acid
application.

A cervical region can be represented by a time-dependent
intensity signal:

$$
x_r(t), \qquad t = 1,\ldots,17,
$$

where \(r\) identifies a spatial region.

The central idea is that different temporal responses may
carry information about whether expert reviewers identify
a region as exhibiting acetowhitening.

<details class="cervical-clinical-details">
  <summary>View example clinical image sequence</summary>

  <p class="clinical-image-note">
    The following figure contains clinical colposcopy photographs.
  </p>

  <figure class="cervical-research-figure">
    <img
      src="{{ '/assets/images/cervical/acetowhite_progression.png' | relative_url }}"
      alt="Cervical images before and after acetic acid application, with expert annotation agreement map"
      loading="lazy"
    >
    <figcaption>
      <strong>Temporal acetowhitening response.</strong>
      Representative cervical images before and after acetic
      acid application, alongside an expert annotation
      agreement map. The sequence illustrates the transient
      visual changes used in the analysis.
      Original Figure 1, Clark et al. (2026).
    </figcaption>
  </figure>
</details>

---

## 2. Extracting Temporal Signals

To study local temporal behavior, images within each
colposcopy sequence are spatially registered and cropped
to the relevant cervical region.

Each image is then divided into 5-by-5-pixel regions,
which are tracked across the sequence.

The median green-channel intensity of each region
provides a local time series.

<figure class="cervical-research-figure">
  <img
    src="{{ '/assets/images/cervical/acetowhite_pipeline.png' | relative_url }}"
    alt="Pipeline for extracting regional time series from registered cervical images"
    loading="lazy"
  >
  <figcaption>
    <strong>Extracting regional temporal information.</strong>
    Registered cervical images are cropped and divided
    into small spatial regions. Median intensity values
    from corresponding regions are assembled into
    temporal signals.
    Original Figure 2, Clark et al. (2026).
  </figcaption>
</figure>

After extraction, each time series is normalized relative
to its initial intensity. Temporal smoothing and quality
checks reduce noise and exclude implausibly abrupt changes.

Statistical descriptors and time-series clustering then
provide features for downstream classification.

---

## 3. Temporal Clustering and Expert Agreement

The extracted time series can exhibit different patterns
of intensity change.

We use time-series clustering to group regions with
similar temporal behavior. In the published analysis,
ten clusters were ordered by the overall intensity change
in their representative trajectories.

<figure class="cervical-research-figure">
  <img
    src="{{ '/assets/images/cervical/acetowhite_clustering.png' | relative_url }}"
    alt="Four histograms showing temporal cluster assignments for no, low, medium, and high expert agreement"
    loading="lazy"
  >
  <figcaption>
    <strong>Temporal acetowhitening patterns and expert agreement.</strong>
    Distribution of cluster assignments across four
    levels of expert agreement. Regions with no reviewer
    agreement tend to be associated with clusters exhibiting
    smaller overall temporal intensity changes, whereas
    medium- and high-agreement regions more frequently
    occupy clusters representing larger changes.
    Original Figure 3, Clark et al. (2026).
  </figcaption>
</figure>

The shift in these distributions illustrates a relationship
between temporal acetowhitening dynamics and the regions
identified by expert colposcopists.

Importantly, these clusters describe the behavior of the
image time series; they are not themselves histological
diagnoses.

---

## 4. Generating Synthetic Annotations

Temporal clustering information and statistical features
are used to train an XGBoost model to predict local levels
of expert annotation agreement.

Predictions from individual regions are assembled into
spatial maps, providing a model-generated approximation
of the regions that expert reviewers might annotate.

The agreement categories are:

- **No agreement:** No reviewers marked the region
- **Low agreement:** One or two reviewers
- **Medium agreement:** Three or four reviewers
- **High agreement:** All five reviewers

<figure class="cervical-research-figure cervical-narrow-figure">
  <img
    src="{{ '/assets/images/cervical/acetowhitening_inference_full_figure.png' | relative_url }}"
    alt="Expert annotation agreement maps compared with machine-learning-generated synthetic agreement maps"
    loading="lazy"
  >
  <figcaption>
    <strong>Expert annotations versus synthetic predictions.</strong>
    Expert agreement maps (left) are compared with
    model-generated agreement maps (right). The model
    frequently identifies regions associated with
    stronger expert agreement, although predicted
    boundaries and agreement levels do not always
    reproduce the annotations exactly.
    Original Figure 4, Clark et al. (2026).
  </figcaption>
</figure>

These predictions approximate patterns of expert
annotation agreement rather than directly establishing
the presence of histologically confirmed precancer.

---

## 5. Preliminary Histological Comparison

To explore potential clinical relevance, predictions
were compared with localized punch-biopsy results
from 24 examinations, covering 44 biopsied regions.

This comparison provides an initial assessment of whether
model-generated agreement maps correspond to regions
with clinically significant histological findings.

<details class="cervical-clinical-details">
  <summary>View biopsy comparison and clinical images</summary>

  <p class="clinical-image-note">
    This figure contains clinical cervical photographs
    and annotated biopsy locations.
  </p>

  <figure class="cervical-research-figure">
    <img
      src="{{ '/assets/images/cervical/histology_comparison.png' | relative_url }}"
      alt="Cervical biopsy locations and histological findings compared with predicted annotation maps"
      loading="lazy"
    >
    <figcaption>
      <strong>Comparing model predictions with localized biopsy findings.</strong>
      Representative cases show biopsy locations and
      their histological results alongside model-generated
      agreement maps. The examples illustrate both
      correspondence with higher-grade findings and
      the limitations of preliminary localized validation.
      Original Figure 5, Clark et al. (2026).
    </figcaption>
  </figure>
</details>

The model was trained using expert reviewer annotations,
not biopsy-confirmed diagnoses. Larger and more diverse
histological validation datasets are therefore necessary
before drawing conclusions about clinical diagnostic performance.

---

## Publication

Clark C, Aquilina A, Perkins RB, Papagiannakis E,
Kalpathy-Cramer J. Automating the detection of acetowhite
lesions by classifying the temporal behavior of cervical
regions. *Journal of Lower Genital Tract Disease*.
2026;30(1):31–38.

**DOI:** [10.1097/LGT.0000000000000927](https://doi.org/10.1097/LGT.0000000000000927)
