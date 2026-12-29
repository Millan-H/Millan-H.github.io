---
published: false
layout: page
title: Relative Gradient Stability Pruning
description: Shrinking neural networks by tracking how their gradients behave over time
importance: 3
---

_December 2025 – March 2026_

## The problem

Neural networks usually have far more weights than they need. Pruning removes the less useful ones to make a model smaller. The hard part is deciding which weights to remove, since a score based on only a few data points can be misleading.

## The method

Relative Gradient Stability Pruning gives every weight a running confidence score, based on two signals:

- **The size of the weight.** Small weights tend to push their outputs toward zero, so they usually matter less.
- **The size of its gradient.** A large gradient means the weight had to change a lot to fit a data point, which suggests it matters for getting that data point right.

The two are multiplied together, and the square root is tracked with an exponential moving average, so the score builds up over many steps and relies less on any single data point:

$$
h_w(t) = (1 - \alpha)\sqrt{\lvert \Delta w(t)\, w \rvert} + \alpha\, h_w(t-1), \qquad h_w(0) = 0
$$

$$
C_w(t) = \lvert h_w(t) \rvert
$$

Here $$w$$ is the weight, $$\Delta w(t)$$ is its gradient at step $$t$$, and $$C_w(t)$$ is its confidence score. $$\alpha$$ sets how much of the past score is kept.

Weights are removed gradually, using the cubic schedule from gradual magnitude pruning. It controls what percentage is pruned at each step, which helps avoid pruning too much or too little and gives the network time to adjust.

## Results

- **Images:** on CIFAR-10, MobileNetV2 kept 98.7% of its accuracy with 98.2% of its weights removed. In our experiments, that outperformed SynFlow, RigL, Movement Pruning and Gradual Magnitude Pruning.
- **Language:** the method also carried over to BERT on two text tasks, QQP (spotting duplicate questions) and SST-2 (sentiment).

## Recognition

We received two honorable mentions at the 2026 Los Angeles County Science and Engineering Fair (LACSEF): one in the Engineering Applications category and one for the ICP DAS USA Special Award.

**Built with:** PyTorch, ResNet-18, MobileNetV2, BERT
