We use a markov chain model which has a unique, invariant limiting distribution.

We ensure that the limiting distribution is the function we're hoping to sample from.

We can do that using the "detailed balance equation"
A fundamental property of this is reversibility: a Markov Chain is reversible iff it satisfies the detailed balance equation (which is to say, the stationary distribution pi exists, and pi_{i} P_{ij} = pi_{j}P_{ji})

So we are creating a reversible, ergodic (aperiodic and positive recurrent) Markov Chain whose stationary/equilibrium distribution is the posterior distribution we want to sample from.

It's necessary to be able to compute the value of a function f(x) proportional to our target PDF. We create a Markov Chain with the target PDF as its stationary distribution. Begin with an arbitrary MC with transition matrix Q. Start from a random initial state. Generate a new proposed/candidate state using the "proposal distribution". A simple example of this might be adding some random noise to the previous state. So Q_{ij}, our arbitrary transition matrix, is defined by the proposal distribution. It could for example be Gaussian noise centered at the previous state with some variance."Random walk" Metropolis algorithms are the most commonly used it seems.

Then we compute the acceptance probability, which tells us whether or not our candidate/proposed state move is accepted. 

(some of this is Metropolis-Hastings, I may need to go back and untangle what parts of this are generally MCMC and which are specific to the M-H algorithm)

Mixing time of a MC, the time it takes to converge to the stationary distribution
