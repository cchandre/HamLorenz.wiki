Welcome to the HamLorenz wiki!

The equations of motion for the Hamiltonian Lorenz model are

$$\frac{\mathrm{d} X_n}{\mathrm{d} t} = f(X_n) \sum_{k=1}^K \xi_k \left(X_{n+k}f(X_{n+k}) - X_{n-k}f(X_{n-k}) \right),$$ 

for $n=0,\ldots,N-1$

Here are the main parameters of the model:

- `N` : number of spatial nodes in the Hamiltonian Lorenz model. We assume periodic boundary boundary conditions. 
- `K` : length of spatial correlation (integer)
- `xi` : coefficients associated with the spatial correlation (list of *K* floats)


Reference: 

```bibtex
@article{FEDELE2025134494,
title = {Hamiltonian Lorenz-like models},
journal = {Physica D: Nonlinear Phenomena},
volume = {472},
pages = {134494},
year = {2025},
issn = {0167-2789},
doi = {https://doi.org/10.1016/j.physd.2024.134494},
url = {https://www.sciencedirect.com/science/article/pii/S0167278924004445},
author = {Francesco Fedele and Cristel Chandre and Martin Horvat and Nedjeljka Žagar},
}
```