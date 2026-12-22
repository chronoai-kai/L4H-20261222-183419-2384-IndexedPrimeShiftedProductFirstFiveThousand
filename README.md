# The first five thousand cases of the prime divisor conjecture

## Original statement

For every integer $1\le n\le 5000$, if $p_n$ is the $n$th prime with $p_1=2$, then $2^n p_n+1$ has a prime divisor strictly greater than $p_n$.

## Source or original work

MaximkaRpeka123 reports this finite verification in the question. Shahrooz Janbaz edited its wording. The computation has not been independently repeated here.

## Definitions and assumptions

Use the primes in strictly increasing order starting at $2$. For $m>1$, the notation $P^+(m)$ denotes its largest prime divisor. The exponential factor is $2^n$ and the summand $1$ is added to the entire product.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

A conjecture about the largest prime factor

https://api.stackexchange.com/2.3/posts/518420/revisions?site=mathoverflow&filter=%21X%2Ae7ZtwXGmYxmriqOsSXO

Paper 6b2a3de5c2d5ca259e1db6d0 / 3 / root

SHA-256: ba19e65937089659d871ad7ab32392d8af7de55a7d9459d55d277678d1017d21

MathOverflow 518420, revision 3, paragraph 3, reported verification

I have verified the conjecture for all $1\leq n\leq 5000$ and found no counterexamples.
