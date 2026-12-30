---
title: "Where does verifiable computing make sense?"
date: 2026-02-01
tags: [zk, verifiable-computing, ai]
---

Chatted with Patch about verifiable computing use cases—embarrassingly late in my learning journey. It turns out there aren’t that many use cases.

The “zk-shaped” products fall into two broad categories: (1) amortize a computation that is relevant to many independent stakeholders (eg: blockchain state transition, financial clearing and settlement, auctions and matching markets, voting), and (2) computation involving private data (eg: payments, compliance, credentials). Some use cases cut across both categories.

Interestingly, zero-knowledge isn’t always used for the sake of privacy in the amortization use case, but for the sake of *succinctness*, as the most succinct proofs are often zero-knowledge ones. In that case, zero-knowledge is merely *tolerated*, not demanded.

Another interesting thing Patch was adamant about is that *cognition* (eg: neural net forward passes, AI agent tool use (cognition proxy), etc.) is a horrible fit for verifiable computing. Not only are proofs of neural net non-linearities and attention mechanisms quite expensive, verifiable computing is most useful at *contractual interfaces*, not inner thinking. There need to be economic consequences to wrong execution. Wrongthink isn’t it.

Another frame that I found useful was that of validity proofs vs fraud proofs. A system that implements the former at its contractual interfaces incurs a continual “zk tax”, while the latter, by virtue of operating optimistically, incurs no such tax, but occasionally experiences high arbitration costs. So even the amortization use case might be overkill if an optimistic approach can make more sense. This further shrinks the zk use cases to systems where fraud would have catastrophic consequences, or re-computation isn’t an option.

Anyways, this conversation made me wonder why I’ve spent several hours a week for the past year learning about verifiable computing and zero-knowledge proofs. I naively assumed a much larger set of use cases, especially ones related to AI.
