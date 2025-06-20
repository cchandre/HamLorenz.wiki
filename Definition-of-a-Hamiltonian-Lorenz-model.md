A custom Hamiltonian Lorenz model can be defined by specifying `f` or `phi` (or both, if compatible) in the arguments of the element of the class. For instance:
```python
hl = HamLorenz(100, phi=sp.sinh(x))
```
If specified, these functions should be [SymPy](https://www.sympy.org/en/index.html) expressions. The numerical code needs to determine the inverse of the function $\phi$. This inverse is computed in the following way:
* First, SymPy tries to compute the inverse using SymPy's `solve`; if several branches are present, the user is invited to select which branch will be used in the computation.
* If SymPy fails to determine the inverse, the inverse of $\phi$ is computed numerically using SciPy's `root_scalar` with Newton's method. In this case, the numerical computation is much slower than the analytical determination of the inverse. 

## Notes

* A default model is defined by a cubic `phi`, i.e., $\phi(x)=x+x^3/3$.
* If only `f` is specified, `phi` is computed symbolically using SymPy before it is mapped into a NumPy function.
* Vice-versa, if only `phi` is specified, `f` is computed symbolically using SymPy before it is mapped into a NumPy function.
* If both `f` and `phi` are specified, the code checks if they are compatible, i.e., if $f(x)\phi\prime(x)=1$.

---

Correlation within the Hamiltonian Lorenz model is defined through a correlation length $K$ and a vector of coefficients $(\xi_1, \ldots,\xi_k)$.   
By default, $K=1$ and $\xi=1$. 

## Notes

* If the length of `xi` is smaller than `K`, the array `xi` is changed to an array of length `K` with identical values $\xi_1$. A UserWarning is generated. 
* If the length of `xi` is larger than `K`, the array `xi` is truncated to its `K` first values. A UserWarning is generated.


