README: Numerical Analysis of Double Diffusivity Models

1. Overview:
The generated .xlsx files contain the numerical solutions to the generalized Cahn-Hilliard term controlled Double Diffusivity equations as derived in the submitted manuscript. These files allow for the reconstruction of Figures 1 (temporal plot) and 2 (spatial plot), showing how multiple diffusion paths interact over space and time.

2. Files Included:
File	Analysis Type	Primary Variable	Purpose
spatial_data.xlsx	Spatial	$x$ (0 to 1.0)	Shows snapshots of the system at fixed times.
temporal_data.xlsx	Temporal	$t$ (0.1 to 1.0)	Shows "Critical Slowing Down" at fixed positions.

3. Data Mapping for Manuscript Figures:
To Recreate Figure 1 (Temporal Dynamics):
•	Use temporal_data.xlsx.
•	X-Axis: Column A (Time_t).
•	Y-Axis (Top): Columns B, D, F, H. This demonstrates the stability of $\rho$ over time at different $x$ coordinates.
•	Y-Axis (Bottom): Columns C, E, G, I. This shows the relaxation of the order parameter $\phi$.
To Recreate Figure 2 (Spatial Profiles):
•	Use spatial_data.xlsx.
•	X-Axis: Column A (x).
•	Y-Axis (Top): Columns B, D, F, H. Note how the density profile flattens as time $t$ increases.
•	Y-Axis (Bottom): Columns C, E, G, I. This illustrates the widening or narrowing of the interface between the two diffusing species.
4. Technical Note on Discrepancies;
If your plots in Excel show a "spike" at the first data point, ensure you are not accidentally plotting the header row. Additionally, the constant offsets ($+1$ for $\rho$ and $+0.1$ for $\phi$) are included in the data to match the initial conditions $\rho_0$ and $\phi_0$ defined in the model parameters.
