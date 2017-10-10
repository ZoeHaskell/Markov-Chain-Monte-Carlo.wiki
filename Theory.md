We use a markov chain model which has a unique, invariant limiting distribution.

We ensure that the limiting distribution is the function we're hoping to sample from.

It's necessary to be able to compute the value of a function f(x) proportional to our target PDF.

We can do that using the "detailed balance equation"
A fundamental property of this is reversibility: a Markov Chain is reversible iff it satisfies the detailed balance equation (which is to say, the stationary distribution pi exists, and pi_{i} P_{ij} = pi_{j}P_{ji})

So we are creating a reversible, ergodic (aperiodic and positive recurrent) Markov Chain whose stationary/equilibrium distribution is the posterior distribution we want to sample from.

