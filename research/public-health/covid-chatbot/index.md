---
layout: project
title: "COVID-19 Vaccination Chatbot"
subtitle: "Conversational technology and public-health communication"
category: "Public Health"
parent: /research/public-health/
paper_url: "https://doi.org/10.1177/20552076231155679"
---

## Overview

This peer-reviewed proof-of-concept study investigated the
feasibility of an AI-powered natural language processing
chatbot designed to provide COVID-19 vaccination information
in diverse healthcare settings.

The bilingual system supported **English and Spanish**
and was accessible through both SMS and healthcare
providers' websites.

Published in *DIGITAL HEALTH* (2023), the project
combined natural language processing, health communication
theory, and real-world performance monitoring.

## 1. Chatbot Interface

The chatbot allowed patients to ask questions about
vaccination, eligibility, safety, side effects, and
where to obtain vaccines.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/public-health/covid-chatbot/interface.png' | relative_url }}"
    alt="Original COVID-19 vaccination chatbot interface with bilingual welcome screen and example conversation"
    loading="lazy"
  >
  <figcaption>
    <strong>Chatbot interface.</strong>
    Initial and conversational interfaces for the
    COVID-19 vaccine chatbot. Reproduced from
    Figure 1, Zhou et al., <em>DIGITAL HEALTH</em> (2023).
  </figcaption>
</figure>

## 2. NLP Architecture and Response Selection

The system classified user questions into predefined
vaccine-related **intents**, then retrieved a corresponding
response from a curated message library.

The initial system contained **51 intents** covering
topics such as vaccine safety, effectiveness,
eligibility, scheduling, and misinformation.

To accommodate different ways of asking the same
question, the team developed multiple question
variations for each intent.

When classification confidence was below **75%**,
the chatbot offered a selection of likely intents
rather than relying solely on a direct response.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/public-health/covid-chatbot/flow.png' | relative_url }}"
    alt="Original process diagrams showing the webbot and SMS textbot intent recognition and response workflows"
    loading="lazy"
  >
  <figcaption>
    <strong>Webbot and textbot process flows.</strong>
    NLP-based intent recognition, confidence-based
    fallback, and response delivery across the two
    deployment channels. Reproduced from Figure 2,
    Zhou et al., <em>DIGITAL HEALTH</em> (2023).
  </figcaption>
</figure>

The response library was developed using health
communication principles, with attention to
readability, cultural relevance, and bilingual
accessibility.

## 3. Deployment and Performance

The chatbot was deployed with **five Colorado
healthcare delivery systems** between April 2021
and March 2022.

During the study, **2,479 users** engaged with
the system, generating **3,994 COVID-19-relevant
questions**.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/public-health/covid-chatbot/queries.png' | relative_url }}"
    alt="Cumulative weekly chatbot users and nonnumerical queries between March 2021 and March 2022"
    loading="lazy"
  >
  <figcaption>
    <strong>Cumulative users and queries.</strong>
    Growth in chatbot engagement over the study
    period. Reproduced from Figure 3,
    Zhou et al., <em>DIGITAL HEALTH</em> (2023).
  </figcaption>
</figure>

The most frequent topics included booster doses
and vaccination locations.

Across evaluated nonnumerical, nongreeting
interactions, the average response-matching
accuracy was **74.8%**. The reported accuracy
increased from **54.0%** during the initial week
to **91.1%** at the end of the study.

The findings demonstrated the feasibility of
deploying an adaptive, bilingual chatbot to
support public-health information delivery.
The study evaluated feasibility and performance;
it did not establish a causal effect on
vaccination uptake.

## 4. My Contribution

As a coauthor, my documented responsibilities
included **monitoring the chatbot's performance
and conducting data analysis**.

This work contributed to evaluating the system's
real-world behavior, user engagement, and accuracy
as vaccination guidance and user questions evolved.

## 5. Publication

**Zhou S, Silvasstar J, Clark C, Salyers AJ,
Chavez C, Bull SS.**

*An artificially intelligent, natural language
processing chatbot designed to promote COVID-19
vaccination: A proof-of-concept pilot study.*

**DIGITAL HEALTH**, 2023;9:1–17.

[Read the published paper](https://doi.org/10.1177/20552076231155679)

**Figure attribution:** Figures 1–3 reproduced from
the published article by Zhou and colleagues (2023).
The article is distributed under the
Creative Commons Attribution-NonCommercial-NoDerivatives
4.0 license. Figures are presented unchanged from the
supplied published versions.
