# `plot_timeseries` Function

## Purpose

Visualizes the spatiotemporal evolution of the system state and its desymmetrized version using Hovmöller diagrams.

## Parameters

* `sol`: A `solve_ivp` solution object containing the system's time evolution data.

## Description

This function generates two **Hovmöller diagrams**:

1. The raw time series of the system variable $X_n(t)$
2. A **desymmetrized** version using `self.desymmetrize`

Both diagrams:

* Show spatial index $n$ on the x-axis and time $t$ on the y-axis (reversed, i.e., later times appear at the top).
* Use a diverging colormap (`'RdBu_r'`) to highlight positive and negative values.

## Layout

* Uses `matplotlib.gridspec` to create a 4-column layout:

  * Left and right columns for **colorbars**
  * Middle columns for the **original** and **desymmetrized** fields
* Colorbars are labeled with $X_n(t)$

## Notes

* `self.N` defines the spatial dimension.
* The desymmetrization is useful to uncover underlying coherent structures by removing global symmetries.

## Output

Displays the two time series diagrams side by side with corresponding colorbars.

