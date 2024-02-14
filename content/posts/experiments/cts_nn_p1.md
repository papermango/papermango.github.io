---
title: "Analysing cyclic tag systems with machine learning, part 1"
date: 2024-01-22T13:50:32-06:00
summary: "Learning PyTorch with a basic neural network"
draft: true
---

This post was meant to come after a part 2 post to my [last post](../cyclictagsystems) which would have detailed the development process for my cyclic tag system simulator, which I moved to its own [GitHub](https://github.com/papermango/cyts) and named `cyts.` That post ended up taking far longer than expected, so this is coming first.

## Why I'm using neural networks

As I explain in the [project page here](../../../projects/cyts/#data-driven-cyclic-tag-system-analysis), I want to find heuristics to estimate whether a cyclic tag system halts or not. This is essentially approximating the halting problem for a finite set of programs. Specifically using neural networks is largely a tool for me to learn neural networks, but I also realized that nonlinearity would be required in tackling this problem. To see why, it's helpful to graph the data: