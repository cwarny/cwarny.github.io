---
title: Sum-check is just tensor contraction
date: 2026-12-29
tags: [zk, mathematics]
---

I've always found the polynomial notation unnecessarily
intimidating. Let's start with a matrix $A \in \mathbb{F}^{2 \times 2}$.

Its multilinear extension is simply:

$$
\widetilde{A}(x,y) =
\begin{bmatrix}1-x & x\end{bmatrix}
A
\begin{bmatrix}1-y \\ y\end{bmatrix}
$$

Or, in PyTorch:

```python
def mle(A, x, y):
    u = torch.tensor([1-x, x])
    v = torch.tensor([1-y, y])
    return u @ A @ v
```