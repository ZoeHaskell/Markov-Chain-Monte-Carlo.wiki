Metropolis-Hastings Algorithm

We generate a candidate/proposed value

Gibbs Sampling

Arguably the most common, there are still some instances where it will be inefficient, if it takes a long time to explore high-density regions, it may not get everywhere it needs to go (this has to do with the "mixing" of the chains, but I need to understand that in more detail) Technically a special case of M-H, where you can only sample from a conditional distribution? Not 100% sure I follow that.

Hamiltonian Metropolis MC algorithm

Uses an analogy from physics of a particle moving on a hypersurface and describes the posterior distribution as a Hamiltonian, which has terms for potential and kinetic energy; essentially simulates Hamiltonian dynamics.

Bootstrap Sampling

We sample randomly, with replacement, this is a subset of "resampling" in general. Frequently we use the ecdf of the sample to estimate properties of its theoretical distribution. Is the data iid? 

