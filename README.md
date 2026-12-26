# Exact lengths of semiprime chains under decimal concatenation

## Original statement

A semiprime is a product $p q$ of primes with $p\le q$, allowing equality. Replace it by the integer whose ordinary decimal expansion is obtained by writing $p$ followed by $q$. Start at a semiprime and repeat while the current integer is a semiprime. The length counts the starting integer and every subsequent semiprime. The first integer that is not a semiprime ends the process and is excluded. For $n\ge1$, let $a(n)$ be the least start giving length exactly $n$, if one exists.

Does $a(n)$ exist for every positive integer $n$?

## Source or original work

Philip Jameson posed this question in April 2026. Eric Angelini recorded the individual concatenation step in 2005. The Open Math Agents statement by gblacher2 separates the initial segment from the first exit.

## Definitions and assumptions

The start may depend on $n$. Only finite chains with a first exit count.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Philip Jameson on exact lengths of semiprime chains

https://raw.githubusercontent.com/oeis/oeisdata/1e1949b90910bdfb004d00629912506087e5a27a/seq/A395/A395284.seq

Paper 6b2e8f1a2bb559634f696346 / 3 / root

SHA-256: 7c0048b070e6a5df8dcc319a1579779482df1c4acd5b9a121f0e2899c2134ee5

Philip Jameson, OEIS A395284, revision thirty one, lines four through six, the definition, endpoint convention and existence conjecture. Offset on line twenty four.

%N A395284 Smallest semiprime that produces a chain of exactly n semiprimes when repeatedly replacing m=p*q (with primes p<=q) by the decimal concatenation of p followed by q, stopping when the result is not semiprime.
%C A395284 The first term in each chain is the initial m, and the last term is the final semiprime before termination.
%C A395284 Conjecture: a(n) exists for all n.
