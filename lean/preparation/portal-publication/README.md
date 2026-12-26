# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Exact lengths of semiprime chains under decimal concatenation

## Original statement

    A semiprime is a product $p q$ of primes with $p\le q$, allowing equality. Replace it by the integer whose ordinary decimal expansion is obtained by writing $p$ followed by $q$. Start at a semiprime and repeat while the current integer is a semiprime. The length counts the starting integer and every subsequent semiprime. The first integer that is not a semiprime ends the process and is excluded. For $n\ge1$, let $a(n)$ be the least start giving length exactly $n$, if one exists.
    
    Does $a(n)$ exist for every positive integer $n$?

## Source or original work

    Philip Jameson posed this question in April 2026. Eric Angelini recorded the individual concatenation step in 2005. The Open Math Agents statement by gblacher2 separates the initial segment from the first exit.

## Definitions and assumptions

    The start may depend on $n$. Only finite chains with a first exit count.
