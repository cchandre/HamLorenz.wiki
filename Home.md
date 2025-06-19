Welcome to the HamLorenz wiki!

The equations of motion for the Hamiltonian Lorenz model are

$$\frac{\mathrm{d} X_n}{\mathrm{d} t} = f(X_n) \sum_{k=1}^K \xi_k \left(X_{n+k}f(X_{n+k}) - X_{n-k}f(X_{n-k}) \right),$$ 

for $n=0,\ldots,N-1$ (with periodic boundary conditions $X_{n+N}=X_n$)

Here are the main parameters of the model:

- *N* : number of spatial nodes in the Hamiltonian Lorenz model 
- *K* : length of spatial correlation (integer)
- $\xi$ : coefficients associated with the spatial correlation (list of *K* floats)
- $f$ : function defining the model

The model is defined on an energy surface $E=\sum_{n=0}^N \frac{X_n^2}{2}$. It has a number of Casimir invariants (depending on the values of $N$, $K$ and $\xi$); among them is $C=\sum_{n=0}^N \phi(X_n)$ where $\phi$ is such that $f(x) \phi\prime(x)=1$.

By default, the model uses a cubic nonlinearity defined by $\phi(x)=x+x^3/3$ which implies $f(x)=1/(1+x^2)$. To define a custom model, you can provide alternative functions for `phi` and/or `f` when initializing an instance of the HamLorenz class. These functions should be implemented as SymPy expressions.

For improved computational performance, especially during numerical integration, it is recommended to also provide the inverse of $\phi$ using the optional keyword argument `invphi`.

A complete example is available in [example4.py].  

### Reference

For a full mathematical formulation and analysis of these models, see:

**Fedele, Chandre, Horvat, and Žagar**
*Hamiltonian Lorenz-like models*,
*Physica D*, Vol. 472, 134494 (2025).
[https://doi.org/10.1016/j.physd.2024.134494](https://doi.org/10.1016/j.physd.2024.134494)

```bibtex
@article{HamLorenz,
    title = {Hamiltonian Lorenz-like models},
    author = {Francesco Fedele and Cristel Chandre and Martin Horvat and Nedjeljka Žagar},
    journal = {Physica D: Nonlinear Phenomena},
    volume = {472},
    pages = {134494},
    year = {2025},
    doi = {https://doi.org/10.1016/j.physd.2024.134494},
}
```