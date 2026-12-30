---
title: Zero-knowledge in plain English
date: 2025-11-30
tags: [zk, verifiable-computing]
---

I need to learn to explain simply what zero-knowledge tech is. Here’s an attempt:

Zero-knowledge technology allows one (principal) to outsource a task (to an agent) and *easily* verify it was carried out correctly (e.g.: without redoing any of its steps) and without learning the details of its internal execution or any confidential information involved in the task (data private to the agent, such as the weights of a neural net used in the task). An important caveat is that the task must have a fully-specified methodology (i.e. the task reduces to a deterministic computable function). For such tasks, ZK tech eliminates the moral hazard problem between a principal and an agent. If the principal needs guarantees that the confidential information used by the agent is authentic, they can require a pre-commitment or a third-party authentication of that information.
