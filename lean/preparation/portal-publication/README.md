# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Positive natural density gives bounded gaps in common recurring differences

## Original statement

    Let $n\ge 1$ and let $A_1,\ldots,A_n\subseteq\mathbb{N}$ each have positive natural density. Then $\bigcap_{i=1}^{n}D(A_i)$ has bounded gaps.

## Source or original work

    Erdős and Graham, 1980, page 50, finite-intersection sentence. Related to Erdős Problem 332.

## Definitions and assumptions

    A set $A\subseteq\mathbb{N}$ has positive natural density if the limit $\lim_{N\to\infty}|A\cap[0,N)|/N$ exists and is positive. For $A\subseteq\mathbb{N}$, let $D(A)$ be the set of integers $d$ for which infinitely many ordered pairs $(a,b)\in A\times A$ satisfy $a-b=d$. A set of integers has bounded gaps if there is an integer $H\ge 1$ such that every interval $[z,z+H)$ with $z\in\mathbb{Z}$ meets the set.
