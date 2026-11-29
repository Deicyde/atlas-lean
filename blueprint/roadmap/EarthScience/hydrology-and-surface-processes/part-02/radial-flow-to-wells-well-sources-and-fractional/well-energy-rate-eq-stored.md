# Production enthalpy from the stored cell state

Consider a chain of $n$ cells. Suppose that every cell $i$ has porosity $\varphi_i > 0$ and fluid
density $\rho_i > 0$, stores the fluid mass $m_i = \varphi_i \rho_i$ per unit volume, and stores
the fluid energy $E_i = m_i e_i$, where $e_i$ is the specific internal energy of the fluid (no rock
energy is stored). Let $p_i$ be the cell pressure. Then for all injection rates
$q^{\mathrm{I}}_i$, injected specific enthalpies $h^{\mathrm{I}}_i$ and production rates
$q^{\mathrm{P}}_i$ the [well energy rate](well-energy-rate.md) of cell $i$ is

$$q^{\mathrm{I}}_i h^{\mathrm{I}}_i - q^{\mathrm{P}}_i \, \frac{E_i + \varphi_i p_i}{m_i}.$$
