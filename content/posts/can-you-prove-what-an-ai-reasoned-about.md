---
title: "Can you prove what an ai reasoned about?"
date: 2026-03-26
tags: [zk, deep-learning, interpretability]
---

A friend asked me what I think about “proof of reasoning”—zk proof that an AI really reasoned about what it said it reasoned about. I told him it’s unclear to me how proof of execution could be leveraged here. Since you can’t trust the chain-of-thought on the scratchpad, you would need to produce a proof that the right neurons fired in the right pattern, which requires knowledge of the meaning of all possible neural circuits, which seems intractable.

We can probably produce proofs of the Golden Gate circuit firing in Golden Gate Claude. But a similar mapping of all circuits in a neural net, which would be required for general proof of reasoning, seems intractable to me.

A proof of correct execution for some function (e.g. a neural net) requires the wiring (ops) of the neural net to be publicly known (the weights can remain private). The prover collects the execution trace of the neural net (or “evaluation circuit”), then builds a proof that the execution trace satisfies a checking circuit derived from the evaluation circuit. The checking circuit does a bunch of local checks on the execution trace all the way to the claimed output and confirms whether or not the execution trace is consistent with the claimed output from the evaluation circuit.

So my understanding is that, to prove reasoning, you would essentially need to split up the neural net circuit into a set of non-overlapping subcircuits whose outputs have known meanings, and for each of those subcircuits, build a similar execution trace with claimed outputs, derive a checking circuit and associated proof. You could perhaps target only specific subcircuits inside the neural net for proof, instead of all circuits. But it seems to me like a prerequisite is this mapping of the meaning of the subcircuits you want to ensure were triggered by the reasoning.

Another issue is that the meaning of such subcircuits is really hard to pin down as their meaning is contextual with all the other subcircuits firing during an execution. Proving that the Golden Gate subcircuit fired does not mean that the model necessarily had “bridge thoughts”, but that something related to Golden Gate played some kind of inferential role, not that the model “reasoned about Golden Gate”.
