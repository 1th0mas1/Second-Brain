---
old: false
Tags:
  - w-ing
Index: 16.3
Class:
  - Atmospheres and Oceans
Topics:
  - Climate sensitivity
---
up: [[Atmospheres and Oceans.base]]

# Emission level approximation

- like to develop a wavelength-dependent description of outgoing long-wave radiation
	- related to spectral resolved emission temperature at each frequency
$$
\text{OLR}_{\nu{}}= \pi{} B(\nu{},T_{e}(\nu{}))
$$
- implies emission temperature is not at a fixed height, varies throughout atmosphere as a function of frequency
- we will use so-called *emission level approximation*
![[Pasted image 20261123114950.png|554]]
- emission at a given frequency predominantly escapes to space at the optical depth $\tau{}_{\nu{}} = 1{}$
- here our optical depth for a given greenhouse gas with mass density $\rho{}_{GHG}{}$ written as
$$
\tau{}_{\nu{}}(z) = \int_{z}^{\infty } k_{\text{ref}}(\nu{})\frac{p}{p_{\text{ref}}} \rho{}_{GHG}dz'
$$
- here $k_{\text{ref}}(\nu{}){}$ is frequency-dependent mass absorption coefficient of greenhouse gas
	- evaluated at reference pressure $p_{\text{ref}}{}$
	- extra term of $p{}$ incorporates effect of pressure broadening the effective cross-section
	- we've been using emission level approximation throughout our lectures as a rule of thumb
		- use it to develop a simple spectral model of forcing due to greenhouse gases
		- our emission pressure $p_{e}{}$ defined such that
$$
\tau{}_{\nu{}}(p_{e}(\nu{})) =1
$$



# Related