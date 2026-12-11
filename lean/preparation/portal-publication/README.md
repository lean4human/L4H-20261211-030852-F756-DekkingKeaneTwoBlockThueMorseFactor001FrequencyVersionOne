# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Frequency of zero-zero-one in the Thue–Morse two-block fixed point

## Original statement

    Let $x^{(00)}=x_0x_1\cdots$ be the binary fixed point defined below. For each positive integer $N$, count the occurrences of $001$ contained in its prefix of length $N$. Count every starting position, allowing overlaps.
    
    $$
    C_N=\#\bigl\{i\in\mathbb{N}\mid i+2<N,\ (x_i,x_{i+1},x_{i+2})=(0,0,1)\bigr\}.
    $$
    
    The conjecture is that the limit exists and has the following value.
    
    $$
    \lim_{N\to\infty}\frac{C_N}{N}=\frac18.
    $$

## Source or original work

    Michel Dekking and Mike Keane, Two-block substitutions and morphic words, arXiv 2202.13548v1, 28 February 2022. Section 4 defines the fixed point on page 5 and states the conjecture on page 6 as the second factor-frequency example in the paragraph immediately before Conjecture 4.

## Definitions and assumptions

    The word $x^{(00)}=x_0x_1\cdots$ starts with $x_0=x_1=0$ and is fixed by the following two-block substitution from the first arXiv version. The rule acts on consecutive disjoint pairs starting at position zero.
    
    $$
    \kappa_{\mathrm{TM}}(00)=001,\quad
    \kappa_{\mathrm{TM}}(01)=010,\quad
    \kappa_{\mathrm{TM}}(10)=101,\quad
    \kappa_{\mathrm{TM}}(11)=110.
    $$
    
    Equivalently, its letters satisfy the following recurrences for every nonnegative integer $n$.
    
    $$
    x_{3n}=x_{2n},\qquad
    x_{3n+1}=x_{2n+1},\qquad
    x_{3n+2}=1-x_{2n+1}.
    $$
