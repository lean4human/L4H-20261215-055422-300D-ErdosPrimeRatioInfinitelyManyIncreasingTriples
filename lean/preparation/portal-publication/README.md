# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s question on infinitely many strictly increasing triples of consecutive prime-to-index ratios

## Original statement

    Are there infinitely many positive integers $n$ for which
    
    $$u_n<u_{n+1}<u_{n+2}\,?$$

## Source or original work

    Paul Erdős asks about this strict three-term pattern on page 204 of Some Recent Advances and Current Problems in Number Theory (1965), in the same sentence as the corresponding question about decreasing triples.

## Definitions and assumptions

    The indices in the paper start at $1$. For each integer $n\ge 1$, $p_n$ is the $n$th prime in increasing order, and $u_n=p_n/n$ is a real number.

## Source attribution

Authors: Paul Erdős

Location: Er65b, p. 204, increasing alternative in the sentence beginning “We do not know if”.

Registration kind: `written-result`

Erdős’s two-consecutive-large-gaps theorem of 1949, cited immediately after the question in Er65b, implies the answer with the prime number theorem. Ford, Maynard and Tao give a stronger bound in Theorem 1 of Chains of Large Gaps Between Primes. The argument follows from the 1949 theorem recalled on the same page as the question.

Previous manuscript commit: `0d6cb28120e489f7a0958124b927fce94ea0baa9`

## 中文题名

Erdős 关于相邻三项素数与序号之比严格递增无穷多次的问题

## 中文题面

是否存在无穷多个正整数 $n$ 满足

$$u_n<u_{n+1}<u_{n+2}\,?$$

## 中文假设

原文从 $1$ 开始编号。对每个整数 $n\ge 1$，$p_n$ 是按从小到大排列的第 $n$ 个素数，$u_n=p_n/n$ 是实数。

## 中文来源说明

Paul Erdős 在《数论的若干近期进展与当前问题》（1965）第 204 页提出这一三项严格递增模式，同句还询问了严格递减模式。

## Mathematical value

The target isolates the two consecutive strict increases as an infinitude problem. It makes the implication from a theorem about two consecutive large prime gaps explicit.

## 中文价值说明

目标刻画连续两次严格上升出现无穷多次的命题，可精确核对同时控制两个相邻大素数间隔的定理如何推出它。
