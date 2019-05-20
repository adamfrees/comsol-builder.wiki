# Motivation

All semiconductor-based quantum devices rely on using electrodes to trap and manipulate some small number of charge carriers within the device. In Si/SiGe devices, electrons are confined to a thin layer of Si, creating an effective 2-dimensional electron gas (2DEG). The electron density within this 2DEG is manipulated via the voltages placed on the electrodes that sit above the 2DEG. It is useful to use simulations to estimate how the electrode voltages affect the electron density in the 2DEG.

COMSOL can be used to estimate the electron density within a simulated semiconductor device. While in principle one could use a self-consistent Schrodinger-Poisson solver to find the number of electrons in the 2DEG for a given combination of voltages, this method is in many cases prohibitively expensive. Instead, we make use of the [Thomas-Fermi approximation](https://en.wikipedia.org/wiki/Thomas%E2%80%93Fermi_model). On this page, we explain the Thomas-Fermi approximation, and describe how it is implemented here.

# Thomas-Fermi Approximation

The primary assumption of the Thomas-Fermi approximation is that charge is not quantized. As shown in Eq. 1.113 of _The Physics of Low-Dimensional Semiconductors_ by John H. Davies, this leads to

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\Large&space;n_{2D}=\int{n(E)}f(E,E_F,T)dE," title="\Large n_{2D}=\int{n(E)}f(E,E_F,T)dE," /></p>

where _n_<sub>2D</sub> is the 2D density of the electrons within the 2DEG, _n(E)_ is the 2D density of states, and _f(E,E_F,T)_ is the Fermi-Dirac distribution. Assuming low temperature, the Fermi-Dirac distribution becomes a step function, leading to

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\Large&space;n_{2D}=2{\times}2{\times}\frac{m^*}{\pi\hbar^2}(E_F-E_C)," title="\Large n_{2D}=2{\times}2{\times}\frac{m^*}{\pi\hbar^2}(E_F-E_C)," /></p>

where _m_<sup>*</sup> is the transverse effective mass of an electron in Si (0.19 _m<sub>e</sub>_) and _E<sub>C</sub>_ is the shift in the conduction band due to [band bending](https://en.wikipedia.org/wiki/Band_diagram#Band_bending). The two factors of 2 come from the valley degeneracy and the spin degeneracy.