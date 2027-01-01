---
title: Projects
layout: projects
---

## Motional

{{< project "PlanZero" "Contributor" "2025–present" >}}
Our latest ML planner doubles as a driving simulator and a driving policy. We train it using reinforcement learning with extensive self-play.
{{< /project >}}

{{< project "Experimental planner" "Creator" "2025" "https://cwarny.medium.com/how-to-design-an-autonomous-vehicle-software-stack-3f8fc1eca6fa" >}}
Our ML planner used a relatively simple generator and left most of the work to the ranker. I moved more of the intelligence into a multimodal generator and kept the ranker to choose between modes.
{{< /project >}}

{{< project "Implicit tracker" "Creator" "2024" "https://cwarny.medium.com/modern-perception-in-autonomous-vehicles-c3b80239597b" >}}
I combined our separate detection and tracking modules into a single model using query-based attention.
{{< /project >}}

{{< project "Track refinement network" "Creator" "2022–2023" >}}
I built a neural network that uses a sequence of detections of the same road user to refine estimates of their state over time.
{{< /project >}}

## Amazon

{{< project "3Pi18n" "Creator" "2021" >}}
I designed a tool that automatically adapted third-party Alexa Skills written in one language to work in several others.
{{< /project >}}

{{< project "Vyakarana" "Contributor" "2020" >}}
I was among the first at Alexa to use GPT-2. We used it to generate alternative ways of saying the same thing, giving Alexa Skills developers more diverse training data.
{{< /project >}}

{{< project "Multilingual Alexa" "Contributor" "2019–2021" >}}
I built some of Alexa’s first multilingual models using BERT. One covered Indic languages including Hindi and Telugu. The other, FRITES, covered French, Italian, and Spanish.
{{< /project >}}

{{< project "Satya" "Creator" "2019–2020" >}}
I built an utterance annotation tool we called Satya for no good reason. It offered autocomplete and showed annotators how similar utterances had already been labeled.
{{< /project >}}

{{< project "DeeperNLU" "Creator" "2020–2021" >}}
I built a fast.ai-inspired PyTorch platform for developing natural language understanding models. It replaced our MXNet library, DeepNLU. Naturally, I called it DeeperNLU.
{{< /project >}}

{{< project "Kwaggle" "Creator" "2019" >}}
I built an internal version of Kaggle and ran two competitions across Alexa. One challenged teams to improve Alexa’s intent classifier. The other challenged them to build a multilingual model.
{{< /project >}}

{{< project "Autorelease" "Creator" "2017–2018" >}}
I built a merge bot that batched pull requests and sorted out conflicts between them, dramatically speeding up our releases.
{{< /project >}}
