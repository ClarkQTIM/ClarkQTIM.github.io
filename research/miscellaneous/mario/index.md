---
layout: project
title: "Deep Reinforcement Learning with Super Mario Bros."
subtitle: "Policy gradients, actor-critic learning, and deep Q-networks"
category: "Miscellaneous Research"
status: "Completed research project"
parent: /research/miscellaneous/
---

## Overview

Can a neural network learn to play Super Mario Bros. through
trial and error?

This project explores the mathematical foundations and practical
implementation of several deep reinforcement learning algorithms.
Using the Super Mario Bros. environment, I investigated approaches
to learning policies and action-value functions from interactions
with the game.

The original research notebooks, trained models, and evaluation
code are available in the
[GitHub repository](https://github.com/ClarkQTIM/Policy-Gradient-Deep-Reinforcement-Algorithms-and-Super-Mario-Bros).

## The Reinforcement Learning Problem

At each time step, an agent observes the environment, selects
an action, and receives a reward.

Its objective is to maximize expected cumulative reward:

$$
J(\theta) =
\mathbb{E}_{\tau\sim\pi_\theta}
\left[
\sum_{t=0}^{T}\gamma^t r_t
\right].
$$

Different algorithms approach this objective in different ways.

## Environment and Preprocessing

The experiments use the `gym-super-mario-bros` environment
and PyTorch-based neural-network implementations.

The preprocessing workflow includes:

1. **Environment setup:** Load Super Mario Bros. through Gym.
2. **Action-space restriction:** Use the `JoypadSpace` wrapper
   to define a manageable set of controller actions.
3. **Observation preprocessing:** Investigate grayscale
   observations and frame stacking to represent visual
   information and short-term motion.
4. **Learning:** Train neural networks using the selected
   reinforcement learning algorithm.
5. **Evaluation:** Run trained agents in the game and
   record their behavior.

The notebooks contain the complete implementation and
mathematical derivations. The following sections provide
only a brief overview of each algorithm.

---

## 1. REINFORCE with Rewards-to-Go

REINFORCE is a Monte Carlo policy-gradient algorithm.

The neural network represents a stochastic policy,
assigning probabilities to different actions given
the current state.

Rather than estimating the value of every action directly,
REINFORCE updates the policy using rewards observed
along sampled trajectories.

A rewards-to-go version of the policy-gradient estimator is

$$
\widehat{\nabla_\theta J}
=
\sum_{t=0}^{T}
\nabla_\theta \log\pi_\theta(a_t\mid s_t)
G_t,
$$

where the return from time step t is

$$
G_t =
\sum_{k=t}^{T}\gamma^{k-t}r_k.
$$

Using rewards-to-go associates an action with subsequent
rewards rather than rewards that occurred before it.

<figure class="mario-gameplay">
  <img
    src="{{ '/assets/images/misc/mario/mario_reinforce.gif' | relative_url }}"
    alt="Trained REINFORCE agent playing Super Mario Bros. World 1-1"
    loading="lazy"
  >
  <figcaption>
    REINFORCE with Rewards-to-Go — trained agent playing
    Super Mario Bros. World 1-1.
  </figcaption>
</figure>

---

## 2. Advantage Actor-Critic

Actor-critic algorithms combine two learned components:

- An **actor**, which represents the action-selection policy.
- A **critic**, which estimates the value of states or actions.

The critic provides a reference against which observed
returns can be compared.

An advantage estimate can be written as

$$
A_t = G_t - V_\phi(s_t).
$$

The corresponding policy-gradient update uses this advantage
rather than the unadjusted return:

$$
\widehat{\nabla_\theta J}
=
\sum_t
\nabla_\theta\log\pi_\theta(a_t\mid s_t)A_t.
$$

The value estimate can reduce variance in the policy-gradient
estimator, making learning more stable than using raw
Monte Carlo returns alone.

<figure class="mario-gameplay">
  <img
    src="{{ '/assets/images/misc/mario/mario_a2c.gif' | relative_url }}"
    alt="Trained actor-critic agent playing Super Mario Bros. World 1-1"
    loading="lazy"
  >
  <figcaption>
    Actor-Critic — trained agent playing
    Super Mario Bros. World 1-1.
  </figcaption>
</figure>

---

## 3. Dueling Double DQN with Prioritized Experience Replay

Deep Q-learning takes a different approach from policy gradients.

Instead of directly optimizing a stochastic policy, a
neural network estimates the expected return associated
with different state-action pairs.

The temporal-difference target has the general form

$$
y_t = r_t + \gamma Q_{\theta^-}(s_{t+1},a^*),
$$

with Double DQN selecting the next action through the
online network:

$$
a^* = \operatorname*{arg\,max}_a
Q_\theta(s_{t+1},a).
$$

The implementation also explores two extensions:

**Dueling networks** decompose action values into state-value
and action-advantage components.

**Prioritized experience replay** samples stored experiences
nonuniformly, emphasizing transitions associated with larger
learning errors.

<figure class="mario-gameplay">
  <img
    src="{{ '/assets/images/misc/mario/mario_dqn.gif' | relative_url }}"
    alt="Trained Dueling Double DQN agent playing Super Mario Bros. World 1-1"
    loading="lazy"
  >
  <figcaption>
    Dueling Double DQN with Prioritized Experience Replay —
    trained agent playing Super Mario Bros. World 1-1.
  </figcaption>
</figure>

---

## Additional Algorithms

The repository also explores Trust Region Policy Optimization
(TRPO) and Proximal Policy Optimization (PPO).

These methods limit the magnitude of policy updates through
trust-region constraints or clipped surrogate objectives,
respectively.

The corresponding notebook is included in the repository,
but a PPO gameplay demonstration is not currently featured.

## Gameplay Demonstrations

The three animations above show selected trained-policy
rollouts on World 1-1. Each recording is the best of
20 evaluation attempts, rather than an average-performance
trajectory.

For implementation details, experiment notebooks, model
checkpoints, and evaluation procedures, see the
[complete GitHub repository](https://github.com/ClarkQTIM/Policy-Gradient-Deep-Reinforcement-Algorithms-and-Super-Mario-Bros).

The repository includes instructions for regenerating
the gameplay recordings.
