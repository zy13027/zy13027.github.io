---
layout: page
title: Multi-agent reinforcement learning over noisy channels
description: A MATLAB and Simulink study of how communication errors affect cooperation during grid exploration.
importance: 5
category: learning research
stack_line: MATLAB · Simulink · Reinforcement Learning Toolbox · Communications Toolbox
show_on_zh: true
zh_category: 强化学习
zh_title: 噪声信道下的多智能体强化学习
zh_blurb: 在 MATLAB 和 Simulink 中搭建双智能体网格探索模型，研究通信误码对协作的影响。环境与辅助函数已有单元测试，端到端训练仍待完成。
---

How does a team learn to explore when its messages can arrive corrupted? I used a
grid world in MATLAB and Simulink to study that question.

## Experiment design

- A stationary Guide sees the map and picks one of eight messages. A mobile Scout
  sees the decoded message and picks one of eight moves. The agents share a reward
  that favours exploring new cells and penalises blocked moves.
- Each message passes through a Hamming (7,4) encoder and decoder. The model includes
  a binary symmetric channel and additive white Gaussian noise channels with binary
  and eight-phase shift keying (BPSK and 8-PSK).

## Project status

The repository contains the Simulink model, grid-world code and unit tests for the
environment and its helper functions. The Scout reward connection and end-to-end
training are still open. The project is at the stage of setting up the comparison
between channels.

[View the source and model on GitHub](https://github.com/zy13027/MARL-in-Noise)
