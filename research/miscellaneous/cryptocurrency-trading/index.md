---
layout: project
title: "A Survey of Deep Learning Architectures for Algorithmic Cryptocurrency Trading"
subtitle: "Statistical forecasting, neural networks, and deep reinforcement learning for Bitcoin trading"
category: "Miscellaneous Research · Master's Capstone"
status: "MS Statistics · May 2022"
parent: /research/miscellaneous/
paper_url: "https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf"
code_url: "https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading"
---

## Overview

This project was completed as my master's capstone for the
**MS in Statistics at the University of Colorado Denver**
in May 2022, under the supervision of Dr. Erin Austin,
with Dr. Troy Butler and Dr. Yaning Liu as co-advisors.

The objective was to investigate how different statistical
forecasting methods, neural-network architectures, and
reinforcement-learning algorithms could be used to develop
automated cryptocurrency trading strategies.

Rather than restricting the investigation to one model
family, I compared **eight modeling approaches** spanning
classical time-series analysis, supervised machine learning,
and deep reinforcement learning.

The central question was whether models trained to recognize
or predict market behavior could be translated into
effective trading agents, and how those agents compared
with simpler investment strategies.

The project combines mathematical derivations, feature
engineering, neural-network training, trading simulations,
and comparative evaluation.

---

## 1. Data and Feature Engineering

### Hourly Bitcoin Market Data

The experiments used hourly Bitcoin trading data from
the Bitstamp exchange, obtained through CryptoDataDownload.

The dataset spans **July 2018 through December 2021**,
with the final approximately six months of 2021 reserved
for the principal testing period.

Each observation contained five standard market variables:

- Open price
- High price
- Low price
- Closing price
- Trading volume

### Technical Indicators

I constructed a feature matrix containing **101 variables**
based on price, volume, and technical analysis indicators
calculated over multiple time windows.

These included Bollinger Bands, moving averages, RSI,
MACD, Aroon indicators, normalized average true range,
stochastic oscillators, and Hilbert-transform-based
cycle indicators.

The resulting matrix can be represented as

$$
X_{\mathrm{TA}}\in\mathbb{R}^{n\times101},
$$

where each row represents an hour of market observations.


<!-- BTC technical indicator figure -->
<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/btc_technical_indicators.png' | relative_url }}"
    alt="Bitcoin price with 20-hour and 50-hour moving averages and RSI from October 2018 through February 2019"
    loading="lazy"
  >
  <figcaption>
    <strong>Bitcoin price and selected technical indicators,
    October 2018–February 2019.</strong>
    Hourly BTC/USD closing prices with 20-hour and 50-hour
    simple moving averages (top), and the 14-period Relative
    Strength Index (bottom), including reference levels
    at 30 and 70.
    <strong>Newly generated for this website</strong>
    from the original Bitstamp BTC/USD hourly dataset
    archived with the 2022 master's project.
    This visualization was not taken from the manuscript;
    it illustrates a small selection of the broader
    101-feature engineering pipeline.
  </figcaption>
</figure>

### Principal Component Analysis

Because the feature matrix contained correlated indicators,
I applied Principal Component Analysis (PCA) to reduce
the representation to **20 principal components**.

Using the singular value decomposition,

$$
X_{\mathrm{TA}}=U\Sigma V^\top,
$$

the transformed feature matrix is

$$
X_{\mathrm{PCA}}=X_{\mathrm{TA}}V_{20}.
$$

The leading 20 components captured nearly all the
observed variance in the original feature matrix.

The PCA representation was fitted on training data and
then applied to the validation and testing observations.


<!-- BTC PCA explained variance figure -->
<figure class="ophth-fullwidth-figure">

  <img
    src="{{ '/assets/images/misc/crypto/btc_pca_explained_variance.png' | relative_url }}"
    alt="Cumulative explained variance for Bitcoin market features showing that the first 20 principal components capture nearly all observed variance"
    loading="lazy"
  >

  <figcaption>
    <strong>Cumulative explained variance of Bitcoin market features.</strong>
    The original feature matrix contained 101 variables.
    The leading 20 principal components captured nearly all
    the observed variance, motivating a lower-dimensional
    representation for subsequent modeling.
    Original figure from Clark,
    <em>A Survey of Deep Learning Architectures for
    Algorithmic Cryptocurrency Trading</em>,
    MS Statistics master's project (2022).
  </figcaption>

</figure>

### Prediction Targets

For supervised classification, each hour was labeled
according to the direction of the following hour's
Bitcoin price movement:

$$
y_t =
\begin{cases}
1, & P_{t+1}>P_t,\\
0, & P_{t+1}\leq P_t.
\end{cases}
$$

These labels were translated into Buy/Sell decisions.

The project also investigated forecasts of the next-hour
percentage price change:

$$
r_{t+1}=
\frac{P_{t+1}-P_t}{P_t}.
$$

These predictive outputs formed the basis for
the supervised-learning trading agents.

---

## 2. Comparing Three Families of Algorithms

Eight modeling approaches were organized into three
families, each representing a different perspective
on market prediction or trading decisions.

### A. Classical Statistical Forecasting and Boosting

**Exponential Smoothing (ETS)** modeled the level, trend,
and seasonal structure of Bitcoin price observations.

The basic exponential smoothing update is

$$
\ell_t=\alpha y_t+(1-\alpha)\ell_{t-1}.
$$

**SARIMAX** incorporated autoregressive, moving-average,
differencing, seasonal, and exogenous components.
The technical indicators supplied explanatory information
alongside historical price movements.

**XGBoost** used ensembles of gradient-boosted
decision trees to learn nonlinear relationships
between engineered market features and trading labels.

The ensemble predictor takes the form

$$
\widehat y_i =
\sum_{k=1}^{K} f_k(x_i),
$$

where each function represents a learned regression
or classification tree.

These methods established classical statistical
and machine-learning comparisons for the neural
architectures.

### B. Supervised Neural Networks

Three neural-network families were investigated.

**Multi-Layer Perceptron (MLP)**

A feedforward neural network mapped the PCA features
to a binary trading prediction through a sequence
of learned nonlinear transformations:

$$
h^{(\ell)} =
\sigma\left(
W^{(\ell)}h^{(\ell-1)}+b^{(\ell)}
\right).
$$

**Convolutional Neural Network (CNN)**

The CNN approach represented consecutive market
observations as two-dimensional arrays.

For example, 12 consecutive hours with 20 principal
components produced an input of shape

$$
X_t\in\mathbb{R}^{12\times20\times1}.
$$

Convolutional filters extracted patterns across
the time-feature representation before classification.

The experiments compared windows of **12, 18, and
24 hours**.

**Long Short-Term Memory (LSTM)**

The LSTM models explicitly processed sequential
observations, maintaining learned hidden and cell
states across a window of market data.

A compact expression for the recurrent computation is

$$
(h_t,c_t)=
\operatorname{LSTM}(x_t,h_{t-1},c_{t-1}).
$$

As with the CNNs, the project compared input
sequences of 12, 18, and 24 hours.

Together, these experiments investigated whether
architectures capable of incorporating temporal
structure could improve upon models operating
on individual observations.

### C. Deep Reinforcement Learning

Rather than predicting the next price movement
and subsequently assigning a trading action,
reinforcement-learning agents learned policies
through interaction with a simulated market.

The problem can be described as a Markov
decision process with state, action, reward,
and transition dynamics.

The agent seeks to maximize expected
discounted cumulative reward:

$$
J(\pi)=
\mathbb{E}_{\pi}
\left[
\sum_{t=0}^{T}\gamma^t r_{t+1}
\right].
$$

The project investigated two deep
reinforcement-learning architectures.

**Dueling Double Deep Q-Network with
Prioritized Experience Replay**

This model estimated action values using
a convolutional neural network.

Its implementation combined three techniques:

- Dueling networks, which separate state-value
  and action-advantage estimation.
- Double DQN, which separates next-action
  selection from value evaluation.
- Prioritized experience replay, which emphasizes
  informative stored transitions during training.

The trading policy selected discrete actions
using the learned action-value function:

$$
a_t =
\operatorname*{arg\,max}_{a}
Q_\theta(s_t,a).
$$

**Twin Delayed Deep Deterministic Policy Gradient (TD3)**

TD3 adopted an actor-critic architecture for
continuous actions.

Rather than selecting only between entering
and leaving the market, the actor could
choose a proportional portfolio allocation:

$$
a_t=\mu_\theta(s_t).
$$

Two critic networks estimated action values,
while delayed policy updates and target-policy
smoothing supported learning.

This distinction between discrete trading
decisions and continuous portfolio allocation
became central to the interpretation of the
experiments.

---

## 3. Trading Simulation and Evaluation

After training, the models were evaluated
as trading agents on a held-out period
spanning approximately **July through
December 2021**.

For comparison, I also implemented several
simpler strategies:

- Buy-and-Hold
- Random-action trading
- Relative Strength Index (RSI) agents
- Moving Average Convergence Divergence
  (MACD) agents
- Aroon Oscillator agents

The evaluation investigated the resulting
portfolio trajectories and ending values,
as well as differences among independent
training runs.

This approach considered not only predictive
classification performance, but the
consequences of transforming model outputs
into sequences of investment decisions.


<!-- BTC baseline and SARIMAX results -->

### Baseline Trading Strategies

Before evaluating the trained forecasting and learning
algorithms, I established two benchmark strategies:
**Buy-and-Hold** and **random-action trading**.

These benchmarks provide useful points of comparison.
Buy-and-Hold measures the performance of simply remaining
invested in Bitcoin, while the random agent illustrates
portfolio behavior when trading decisions are made
without a learned forecasting or decision-making model.

#### Buy-and-Hold

The simplest benchmark begins with a **$1,000 investment**
in Bitcoin and holds that position throughout the testing
period.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/buy_and_hold.png' | relative_url }}"
    alt="Buy-and-Hold portfolio value for a 1000 dollar Bitcoin investment during the 2021 testing period"
    loading="lazy"
  >
  <figcaption>
    <strong>Buy-and-Hold benchmark.</strong>
    Portfolio value of an initial $1,000 investment
    in Bitcoin over approximately July–December 2021.
    The strategy remains fully invested throughout
    the testing period.
    Original figure from the 2022 master's manuscript,
    Section 7.A.
  </figcaption>
</figure>

#### Random-Action Trading

To contextualize the behavior of learned trading agents,
I also implemented agents that selected trading actions
randomly.

Multiple independent trajectories illustrate the
variability in portfolio performance arising from
different sequences of trading decisions.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/random_agents.png' | relative_url }}"
    alt="Four random trading agent portfolio trajectories compared with Bitcoin Buy-and-Hold"
    loading="lazy"
  >
  <figcaption>
    <strong>Random-action trading benchmark.</strong>
    Four independent random-agent portfolio trajectories
    compared with Buy-and-Hold over the principal
    Bitcoin testing period.
    Each portfolio begins with $1,000.
    Original figure from the 2022 master's manuscript,
    Section 7.B.
  </figcaption>
</figure>

### Classical Time-Series Forecasting: SARIMAX

Seasonal AutoRegressive Integrated Moving Average with
eXogenous variables (**SARIMAX**) extends classical
time-series forecasting by incorporating historical
dependence, differencing, seasonal patterns, and
additional explanatory variables.

In this project, SARIMAX served as a classical statistical
forecasting approach whose predictions could be translated
into trading decisions.

A general seasonal ARIMAX representation is

$$
\phi(L)\Phi(L^m)(1-L)^d(1-L^m)^D y_t
=
\theta(L)\Theta(L^m)\varepsilon_t
+
\beta^\top x_t.
$$

Here:

- \(y_t\) is the time-series response being modeled.
- \(L\) denotes the lag operator.
- \(\phi\) and \(\Phi\) describe nonseasonal and seasonal
  autoregressive dependence.
- \(\theta\) and \(\Theta\) describe nonseasonal and seasonal
  moving-average dependence.
- \(d\) and \(D\) are the nonseasonal and seasonal
  differencing orders.
- \(m\) is the seasonal period.
- \(x_t\) represents additional explanatory variables,
  with coefficients \(\beta\).
- \(\varepsilon_t\) represents the model innovations.

The model's forecasts were used to produce trading
signals, which were then evaluated through the same
portfolio simulation framework used for the other
strategies.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/sarimax.png' | relative_url }}"
    alt="SARIMAX trading strategy compared with Buy-and-Hold over the Bitcoin 2021 test period"
    loading="lazy"
  >
  <figcaption>
    <strong>SARIMAX trading performance.</strong>
    Portfolio value from an initial $1,000 investment
    when trading actions follow SARIMAX forecasts
    (red dashed line), compared with Buy-and-Hold
    (black solid line), during the approximately
    six-month Bitcoin test period in 2021.
    Original figure from the 2022 master's manuscript,
    Section 7.E.
  </figcaption>
</figure>

The SARIMAX experiment provides a reference for
interpreting the more flexible neural-network and
reinforcement-learning approaches investigated later
in the project.

**Read more:** See
[Section 4.A.ii (SARIMAX mathematical primer),
Section 6.A.ii (model training), and Section 7.E
(investment results) in the master's manuscript](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf).


<!-- BTC CNN 12-hour results -->

### Supervised Deep Learning: 12-Hour CNN

The supervised neural-network experiments investigated
whether models could identify useful trading signals from
the engineered Bitcoin market features.

Among the architectures explored were Multi-Layer
Perceptrons (MLPs), Convolutional Neural Networks
(CNNs), and Long Short-Term Memory networks (LSTMs).

The **12-hour CNN** provides a representative example
of the temporal pattern-recognition approach.

#### Turning Market History into CNN Inputs

Rather than using a single market observation,
the CNN received a matrix constructed from
**12 consecutive hours** of the 20 principal components.

Writing the component values as z, the input
representation is

$$
X_t =
\begin{bmatrix}
z_{t-11,1} & \cdots & z_{t-11,20} \\
\vdots & \ddots & \vdots \\
z_{t,1} & \cdots & z_{t,20}
\end{bmatrix}
\in \mathbb{R}^{12\times20}.
$$

After adding a channel dimension, this becomes
an image-like tensor of shape **12 × 20 × 1**.

Convolutional filters extract patterns across
the time-feature representation. The resulting
learned features are then used to classify
the direction of the next market movement
and generate trading signals.

The project compared input windows of
**12, 18, and 24 hours**.

#### Bitcoin Trading Performance

The following figure shows four independently
trained CNN agents using the 12-hour representation,
evaluated against the Buy-and-Hold benchmark.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/cnn_12_hour.png' | relative_url }}"
    alt="Four 12-hour CNN trading-agent portfolio trajectories compared with Bitcoin Buy-and-Hold during the 2021 testing period"
    loading="lazy"
  >
  <figcaption>
    <strong>Bitcoin trading performance of the 12-hour CNN.</strong>
    Portfolio trajectories for four CNN agents trained
    using the 12-hour market representation, compared
    with Buy-and-Hold (black line).
    All trajectories begin with an initial $1,000 investment.
    The evaluation covers approximately July–December 2021,
    with a slightly adjusted start and end to accommodate
    the CNN input windows.
    Original figure from the 2022 master's manuscript,
    Section 7.H.
  </figcaption>
</figure>

Three of the four CNN agents finished above
Buy-and-Hold in this experiment. The results
illustrate the potential of convolutional feature
extraction on structured market-history inputs,
while also showing variation among independently
trained agents.

#### From Convolutional Features to Trading Policies

The CNN experiments provided a natural connection
to the reinforcement-learning approaches explored
later in the project.

The subsequent **CNN-based Dueling Double DQN**
and **CNN-based TD3** agents incorporated
convolutional representations into architectures
that learned trading decisions through interaction
with a simulated market.

This shifts the emphasis from predicting market
direction to learning how actions affect
portfolio performance through time.

**Read more:** See
[Section 6.B.ii (CNN architecture and training)
and Section 7.H (CNN investing results) in the
2022 master's manuscript](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf).


<!-- BTC deep reinforcement learning results -->

### Deep Reinforcement Learning: Learning to Trade

The final algorithm family approaches cryptocurrency
trading as a **sequential decision-making problem**.

Rather than training a model only to predict whether
the price will increase or decrease, a reinforcement-learning
agent interacts with a simulated market. It observes
the current state, selects an action, receives a reward,
and learns a trading policy intended to improve
its cumulative returns.

The project investigated two CNN-based architectures:
**Dueling Double Deep Q-Networks with Prioritized
Experience Replay** and **Twin Delayed Deep Deterministic
Policy Gradient**.

Both incorporate neural feature extraction, but differ
fundamentally in how they represent and learn
trading actions.

#### Dueling Double DQN with Prioritized Experience Replay

The first architecture extends Deep Q-Learning with
three important ideas:

- **Double DQN** separates action selection from action
  evaluation when calculating learning targets.
- **Dueling networks** estimate the value of a market
  state separately from the relative advantage of
  available actions.
- **Prioritized Experience Replay** places greater
  sampling emphasis on informative past experiences
  during learning.

The defining equation for the dueling architecture is

$$
\hat Q(s,a)
=
\hat V(s)
+
\left[
\hat A(s,a)
-
\frac{1}{|\mathcal A|}
\sum_{a' \in \mathcal A}
\hat A(s,a')
\right].
$$

Here, the Q-value of a trading action combines
the estimated **state value** with the action's
**relative advantage**.

The resulting agent learns to choose among discrete
trading actions based on their estimated long-term
value.

##### Bitcoin Trading Performance — DQN

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/cnn_dueling_double_dqn.png' | relative_url }}"
    alt="Four CNN-based Dueling Double DQN agents with prioritized replay compared with Bitcoin Buy-and-Hold in the 2021 test period"
    loading="lazy"
  >
  <figcaption>
    <strong>CNN-based Dueling Double DQN with
    Prioritized Experience Replay.</strong>
    Four independently trained reinforcement-learning
    agents (colored dashed lines) compared with
    Buy-and-Hold (black solid line).
    Each portfolio begins with $1,000 during the
    principal Bitcoin evaluation period,
    approximately July–December 2021.
    Original figure from the 2022 master's manuscript,
    Section 7.J.
  </figcaption>
</figure>

The DQN agents show comparatively similar trading
trajectories. While they lagged Buy-and-Hold during
substantial portions of the market's rise, the
experiments achieved the highest average final
portfolio value among the investigated architectures
in the principal Bitcoin evaluation.

**Read more:**
[Section 6.C.i (DQN architecture and training)
and Section 7.J (investment results)](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf).

#### Twin Delayed Deep Deterministic Policy Gradient

The second reinforcement-learning architecture,
**TD3**, builds upon deterministic actor-critic
methods.

Unlike DQN, which selects from a discrete action
set, TD3 learns a **continuous policy**.
For this trading problem, continuous actions allow
the agent to adjust the proportion of capital
allocated to Bitcoin.

A central feature of TD3 is its use of
**two critic networks**. A simplified temporal-difference
target takes the form

$$
y_t
=
r_t
+
\gamma
\min_{i \in \{1,2\}}
Q_{\theta_i'}\left(
s_{t+1},
\mu_{\phi'}(s_{t+1})
\right).
$$

The two critics estimate the future value of the
actor's proposed action, and the smaller estimate
is used to construct the learning target.

This clipped double-Q approach is designed to
reduce overestimation of action values. The
full TD3 method additionally includes delayed
policy updates and target-policy smoothing.

##### Bitcoin Trading Performance — TD3

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/cnn_td3.png' | relative_url }}"
    alt="Four CNN-based TD3 agents compared with Bitcoin Buy-and-Hold during the 2021 test period"
    loading="lazy"
  >
  <figcaption>
    <strong>CNN-based Twin Delayed Deep Deterministic
    Policy Gradient (TD3).</strong>
    Four independently trained agents (colored dashed
    lines) compared with Buy-and-Hold (black solid line).
    Each portfolio begins with $1,000 during the
    approximately six-month Bitcoin testing period
    in 2021.
    Original figure from the 2022 master's manuscript,
    Section 7.K.
  </figcaption>
</figure>

The TD3 agents exhibit notably consistent trajectories
across independent training runs, closely tracking many
of the major movements of the Buy-and-Hold benchmark.

Their ability to make continuous adjustments to
portfolio allocation distinguishes this approach
from the discrete Buy/Sell decisions used by DQN.

**Read more:**
[Section 6.C.ii (TD3 architecture and training)
and Section 7.K (investment results)](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf).

#### Comparing the Reinforcement-Learning Agents

The two architectures demonstrate different strengths.

The CNN-based DQN achieved the **highest average
ending portfolio value** in the principal Bitcoin
testing experiment.

However, the CNN-based TD3 was identified in
the manuscript as the **most promising overall
architecture**, particularly because its independently
trained agents produced consistent trajectories
and its continuous-action framework allowed
more flexible portfolio allocation.

The comparison illustrates the distinction
between learning discrete trading decisions
and learning continuous investment policies.

These findings motivated additional experiments
examining the agents' behavior on
**Ethereum and Litecoin**, as well as more recent
market conditions.

For the full discussion, see
[Section 8 of the master's manuscript](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf).


<!-- BTC cross-asset transferability results -->

### Cross-Asset Transferability: Ethereum and Litecoin

The final experiments examined whether a policy trained on
**Bitcoin** could exhibit useful behavior on other
cryptocurrency markets **without retraining**.

Conceptually, the same learned policy was transferred from
the Bitcoin environment to Ethereum and Litecoin:

$$
\pi_\theta^{\mathrm{BTC}}
\longrightarrow
\left\{
\mathcal{E}_{\mathrm{ETH}},\;
\mathcal{E}_{\mathrm{LTC}}
\right\}.
$$

Here, \(\pi_\theta^{\mathrm{BTC}}\) denotes the policy
learned from Bitcoin data, while
\(\mathcal{E}_{\mathrm{ETH}}\) and
\(\mathcal{E}_{\mathrm{LTC}}\) denote the Ethereum
and Litecoin trading environments.

These experiments were intended to evaluate
**model transferability**:
does the trading behavior learned on Bitcoin remain
meaningful when deployed on other, related
cryptocurrency markets?

#### Ethereum

The first transfer experiment evaluates the
Bitcoin-trained CNN-based TD3 agents on Ethereum.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/eth_td3_transfer.png' | relative_url }}"
    alt="Bitcoin-trained CNN-based TD3 agents evaluated on Ethereum, compared with Ethereum Buy-and-Hold"
    loading="lazy"
  >
  <figcaption>
    <strong>Cross-asset transfer to Ethereum.</strong>
    Portfolio trajectories for four Bitcoin-trained
    CNN-based TD3 agents evaluated on Ethereum,
    compared with the Ethereum Buy-and-Hold benchmark
    (black line). Each portfolio begins with a
    $1,000 investment.
    Original figure from the 2022 master's manuscript,
    cross-asset TD3 evaluation.
  </figcaption>
</figure>

The Ethereum results show that the transferred agents
broadly follow the major movements of the market,
while generally remaining below the Buy-and-Hold
benchmark. This suggests that the learned policy
captures some transferable structure, but also that
asset-specific differences limit performance.

#### Litecoin

The second transfer experiment evaluates the same
Bitcoin-trained CNN-based TD3 agents on Litecoin.

<figure class="ophth-fullwidth-figure">
  <img
    src="{{ '/assets/images/misc/crypto/ltc_td3_transfer.png' | relative_url }}"
    alt="Bitcoin-trained CNN-based TD3 agents evaluated on Litecoin, compared with Litecoin Buy-and-Hold"
    loading="lazy"
  >
  <figcaption>
    <strong>Cross-asset transfer to Litecoin.</strong>
    Portfolio trajectories for four Bitcoin-trained
    CNN-based TD3 agents evaluated on Litecoin,
    compared with the Litecoin Buy-and-Hold benchmark
    (black line). Each portfolio begins with a
    $1,000 investment.
    Original figure from the 2022 master's manuscript,
    cross-asset TD3 evaluation.
  </figcaption>
</figure>

The Litecoin experiment shows a similar pattern:
the transferred agents produce consistent trajectories
that track the broad shape of the market, but still
finish below the Buy-and-Hold benchmark.

#### Interpretation

These cross-asset experiments extend the project beyond
Bitcoin and provide a simple test of whether a learned
cryptocurrency trading policy generalizes across related
markets.

The results suggest that the CNN-based TD3 agents
learn behaviors that are at least partially transferable,
since their trajectories remain stable and follow the
general direction of the target assets.

At the same time, the gap relative to Buy-and-Hold
indicates that a policy trained on one cryptocurrency
does not automatically become optimal on another.

This final experiment illustrates both the
**promise** and the **limitations** of transferring
reinforcement-learning strategies across assets.

**Read more:** See the cross-asset TD3 experiments and
discussion in
[Section 7.K and the surrounding discussion in the
2022 master's manuscript](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf).

### Discrete Versus Continuous Decisions

The supervised models and DQN-based agents
generated discrete trading decisions.

In contrast, the TD3 agent could change
its exposure incrementally.

This allowed the comparison of two
decision-making paradigms:

**Discrete action selection:**

$$
a_t\in\{\mathrm{Buy},\mathrm{Sell}\}.
$$

**Continuous allocation:**

$$
a_t\in[0,1],
$$

representing a fraction of the available
portfolio allocated to Bitcoin.

---

## 4. Principal Results

### The Main Bitcoin Test Period

Among the methods evaluated, the
**CNN-based Dueling Double DQN with
Prioritized Experience Replay** achieved
the highest average final portfolio value
during the principal 2021 Bitcoin
testing period.

However, independent training runs
sometimes produced noticeably different
portfolio trajectories.

The **CNN-based TD3** agent exhibited
more consistent behavior across runs
and was able to remain comparatively
close to the Buy-and-Hold trajectory
through significant market movements.

In the manuscript, I identified the TD3
architecture as a particularly promising
direction because of this behavior and
its ability to make incremental
portfolio-allocation decisions.

### The Role of Temporal Information

The CNN and LSTM experiments also highlighted
differences among the investigated input
window lengths.

The 12- and 18-hour representations
often produced more favorable results
than the 24-hour alternatives.

This motivated discussion of the interaction
between historical context, model complexity,
and the ability to learn useful
temporal relationships.

### Additional Markets and Time Periods

The trained CNN-based DQN and TD3
agents were also evaluated on:

- Ethereum
- Litecoin
- Bitcoin, Ethereum, and Litecoin data
  from early 2022

These experiments explored how the
agents behaved outside their main
Bitcoin evaluation period and when
applied to other cryptocurrency markets.

The results varied by asset and period,
providing additional insight into
the behavior of the different agents.

---

## 5. Research Perspective

The main contribution of this project
was a broad computational investigation
of how different statistical and
machine-learning paradigms could be
applied to a common financial
decision-making problem.

Three themes were particularly important.

**Representation learning.**
Market data could be transformed from
raw price and volume observations into
engineered technical indicators and
lower-dimensional statistical features.

**Temporal modeling.**
Different architectures processed
historical observations in distinct ways,
from fixed-size feature vectors to
convolutional windows and recurrent
sequences.

**Prediction versus decision-making.**
Forecasting the direction of the market
is not the same task as learning how
to manage a portfolio through time.

This final distinction connected
supervised learning with the broader
reinforcement-learning framework of
states, actions, policies, and rewards.

The project provided an early opportunity
to investigate many of the mathematical
and computational ideas that would
continue to shape my later work.

---

## Full Manuscript and Code

The complete master's project contains
detailed mathematical primers,
implementation discussions, model
experiments, and additional
portfolio-performance results.

**Author:** Christopher Clark

**Degree:** MS Statistics, University
of Colorado Denver, May 2022

**Advisor:** Dr. Erin Austin

**Co-advisors:** Dr. Troy Butler
and Dr. Yaning Liu

[Read the full master's manuscript](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading/blob/main/Project%20Manuscript.pdf)

[Explore the source code and notebooks](https://github.com/ClarkQTIM/A-Survey-of-Deep-Learning-Architectures-for-Algorithmic-Cryptocurrency-Trading)
