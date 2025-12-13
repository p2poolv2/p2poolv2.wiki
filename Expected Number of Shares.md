# Expected Share Rate

We target one share every ten second interval. $\lambda_{main} = 0.1shares/sec$.

We assume a 600ms contention window when orphans/uncles can be
generated. The contention window $\tau = 0.6s$.

Let $K$ be the number of orphans found during the contention
window. $K \approx Poisson(\lambda\tau)$. Or, $E(K) = \lambda\tau$

With one main chain share we expect the total number of shares to be
$E[total shares per main]= 1 + \lambda_{total} \tau$

Solving 

$$\lambda_{total} = \lambda_{main} * E[\text{total shares per min}] = \lambda_{main}(1 + \lambda_{total}\tau)$$

we get $\lambda_{total} = 1.06$, or 6% higher shares.


We therefore assume one share per 10 second interval for our storage
and bandwidth required analysis.
