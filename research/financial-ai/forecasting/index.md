---
layout: project
title: "Forecasting and Cryptocurrency"
subtitle: "Classical statistical forecasting for cryptocurrency time series"
category: "Financial AI"
parent: /research/financial-ai/
code_url: "https://github.com/ClarkQTIM/Forecasting-and-Cryptocurrency"
---

<!-- Forecasting mathematical walkthrough -->

## Overview

This independent project grew out of an interest in the
**mathematical foundations of classical time-series forecasting**.

Using Bitcoin price data as a practical example, I worked
through autoregressive models, moving-average processes,
differencing, seasonal dependence, and exogenous predictors,
building progressively toward SARIMAX.

The accompanying Python notebooks explore AR, MA, ARMA,
ARIMA, ARIMAX, SARIMA, SARIMAX, and a martingale model.

The primary motivation was educational: to understand how
these models are constructed, what their mathematical
components represent, and how to implement them.

---

## 1. Exploring the Bitcoin Time Series

As a starting point, I examined the behavior of Bitcoin
prices over an approximately 1,000-hour period in
January–February 2022.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/financial-ai/forecasting/btc_price_1000h.png' | relative_url }}"
    alt="Bitcoin hourly closing prices over approximately 1,000 hours in January and February 2022"
    loading="lazy"
  >
  <figcaption>
    <strong>Bitcoin prices in levels.</strong>
    Approximately 1,000 hourly observations from
    January–February 2022.
    Original visualization from the
    <em>Forecasting and Cryptocurrency</em> project.
  </figcaption>
</figure>

Financial time series provide an interesting setting
for studying persistence, dependence across lags,
and the distinction between stationary and
nonstationary processes.

The progression below builds the classical forecasting
framework one component at a time.

---

## 2. Building a Forecasting Model in Five Steps

### Step 1 — Autoregression (AR)

An autoregressive model explains a current observation
through a linear combination of earlier observations.

$$
y_t =
c +
\sum_{i=1}^{p} \phi_i y_{t-i}
+
\varepsilon_t.
$$

Here, `p` is the autoregressive order, `phi_i`
are coefficients on the lagged observations,
and `epsilon_t` is the innovation.

The central idea is that past values contain information
about the present.

### Step 2 — Moving Average (MA)

A statistical moving-average model takes a different
perspective: instead of using lagged observations
directly, it models dependence on previous innovations.

$$
y_t =
\mu +
\varepsilon_t +
\sum_{j=1}^{q} \theta_j \varepsilon_{t-j}.
$$

The order `q` determines how many previous innovations
contribute to the current observation.

This moving-average process should not be confused
with the rolling averages commonly used as
technical indicators in financial markets.

### Step 3 — Combining Them: ARMA

Autoregressive Moving Average (ARMA) models combine
these two sources of temporal dependence.

$$
y_t =
c +
\sum_{i=1}^{p} \phi_i y_{t-i}
+
\varepsilon_t +
\sum_{j=1}^{q} \theta_j \varepsilon_{t-j}.
$$

ARMA models provide a framework for representing
stationary time series using both earlier observations
and earlier innovations.

#### Examining Autocorrelation

Two useful tools for investigating temporal dependence
are the **Autocorrelation Function (ACF)** and
**Partial Autocorrelation Function (PACF)**.

The ACF describes correlations at successive lags,
while the PACF measures dependence at a particular
lag after accounting for intervening observations.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/financial-ai/forecasting/btc_acf_undifferenced.png' | relative_url }}"
    alt="Autocorrelation plot of undifferenced Bitcoin prices showing slowly decaying positive correlations across 100 lags"
    loading="lazy"
  >
  <figcaption>
    <strong>ACF of undifferenced Bitcoin prices.</strong>
    The autocorrelations remain strongly positive
    across many lags and decay gradually.
    Original diagnostic figure from the
    <em>Forecasting and Cryptocurrency</em> project.
  </figcaption>
</figure>

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/financial-ai/forecasting/btc_pacf_undifferenced.png' | relative_url }}"
    alt="Partial autocorrelation plot of undifferenced Bitcoin prices with a prominent lag-one spike"
    loading="lazy"
  >
  <figcaption>
    <strong>PACF of undifferenced Bitcoin prices.</strong>
    The first lag dominates the displayed partial
    autocorrelations.
    Original diagnostic figure from the
    <em>Forecasting and Cryptocurrency</em> project.
  </figcaption>
</figure>

The slow ACF decay is characteristic of a highly
persistent series and motivates examining whether
differencing may be useful.

Because these plots describe the original,
undifferenced price series, they are presented
as exploratory diagnostics rather than a
definitive selection of AR and MA orders.

### Step 4 — Integrated Models: ARIMA

Classical ARMA models are formulated for stationary
series. ARIMA extends the framework by introducing
**differencing**.

Let the backshift operator be defined by

$$
B y_t = y_{t-1}.
$$

Then first-order differencing is

$$
\Delta y_t =
(1-B)y_t =
y_t-y_{t-1}.
$$

More generally, ARIMA applies the ARMA structure
to a differenced series:

$$
\phi(B)(1-B)^d y_t
=
\theta(B)\varepsilon_t.
$$

The order `d` specifies how many times the series
is differenced.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/financial-ai/forecasting/btc_first_difference_1000h.png' | relative_url }}"
    alt="First differences of Bitcoin hourly closing prices over approximately 1,000 hours in January and February 2022"
    loading="lazy"
  >
  <figcaption>
    <strong>First-differenced Bitcoin prices.</strong>
    Hour-to-hour price changes over the corresponding
    January–February 2022 period.
    The transformed series fluctuates around zero,
    illustrating the operation used in ARIMA.
    Original visualization from the
    <em>Forecasting and Cryptocurrency</em> project.
  </figcaption>
</figure>

The contrast between price levels and first differences
illustrates how differencing changes the behavior of
the series. It does not, by itself, establish stationarity.

### Step 5 — Seasonality and Exogenous Variables: SARIMAX

The final extension introduces two additional ideas:

**Seasonality.** Dependence may occur at regular
intervals. A seasonal model incorporates lagged
relationships at multiples of a seasonal period.

**Exogenous variables.** A forecasting model may
also incorporate explanatory variables in addition
to the history of the response itself.

One general regression-with-SARIMA-errors
formulation is

$$
y_t = \beta^\top x_t + u_t,
$$

$$
\phi(B)\Phi(B^s)
(1-B)^d(1-B^s)^D u_t
=
\theta(B)\Theta(B^s)\varepsilon_t.
$$

Here, `s` represents the seasonal period,
`D` the seasonal differencing order,
and `x_t` the vector of exogenous predictors.
The seasonal AR and MA components are represented
by `Phi` and `Theta`.

This combines the ideas developed in the earlier
steps into the broader **SARIMAX** framework.

In the computational notebook, I also explored
the **Relative Strength Index (RSI)** as an
exogenous predictor.

---

## 3. An Alternative Perspective: Martingales

The project also considered the mathematical concept
of a martingale.

A stochastic process is a martingale with respect
to an information filtration when, under the
usual integrability and adaptedness conditions,

$$
\mathbb{E}[X_{t+1}\mid\mathcal F_t]=X_t.
$$

Informally, given all currently available information,
the conditional expectation of the next value is
the current value.

This offers a useful conceptual contrast with
forecasting approaches that seek to model predictable
structure in past observations.

---

## 4. Independent Study and Resources

The project was an exercise in connecting mathematical
definitions to computational implementations.

Working through the models helped build intuition for
lag dependence, innovations, differencing, seasonal
structure, and the role of external variables in
classical forecasting.

The original repository contains both the computational
notebook and a mathematical primer:

- [Time Series Analysis — Jupyter Notebook](https://github.com/ClarkQTIM/Forecasting-and-Cryptocurrency/blob/main/Time%20Series%20Analysis.ipynb)
- [Primer on Classical Statistical Methods](https://github.com/ClarkQTIM/Forecasting-and-Cryptocurrency/blob/main/Primer%20on%20Classical%20Statistical%20Methods.docx)
- [Full GitHub Repository](https://github.com/ClarkQTIM/Forecasting-and-Cryptocurrency)

For the subsequent application of classical forecasting,
supervised deep learning, and reinforcement learning
to algorithmic cryptocurrency trading, see the
[master's capstone project]({{ '/research/financial-ai/cryptocurrency-trading/' | relative_url }}).
