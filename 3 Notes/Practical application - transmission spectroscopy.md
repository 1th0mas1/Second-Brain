---
old: false
Tags:
  - w-ing
Index: 10.1
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 1
---
up: [[Atmospheres and Oceans.base]]

# Practical application - transmission spectroscopy

## Transmission spectroscopy

- proper atmosphere of exoplanets by studying transmission of light from host star through limb of exoplanet
![[Pasted image 20261110141533.png]]
- transmission spectral features larger for exoplanets orbiting smaller stars
- transmission spectral features are a small atmospheric contribution imprinted on top of the total transit depth
- transit depth for solid-body planet given by
$$
\delta{} = \left( \frac{R_{p}}{R_{s}} \right) ^{2}
$$
- thus the terrain depth including atmospheric contributions are
$$
\delta{}_{\lambda{}} = \frac{(R_{p}+A_{H,\lambda{}})^{2}}{R_{*}^{2}}
$$
	- here $A_{H,\lambda{}}{}$ is apparent atmospheric height being probed
$$
A_{H,\lambda{}} = nH = n \frac{RT}{g}
$$
- H is the isothermal pressure scale height
- we can isolate transmission spectral feature amplitude as
$$
\delta{}_{\lambda{},\text{atm}} = \frac{(R_{p}+nH)^{2}}{R_{*}^{2}}-\frac{R_{p}^{2}}{R_{*}^{2}}\approx{} \frac{2R_{p}nH}{R_{*}^{2}} \approx{} \frac{2R_{p}nRT}{gR_{*}^{2}}
$$
- typically, $n \approx{}2{}$ for low spectral resolution observations of cloud-free atmospheres
	- we expect the transmission spectral feature amplitudes to be larger for hotter and lower-gravity planets - larger scale heights
	- expect transmission features to be larger for low mean molecular weight atmospheres

## The case of WASP-43b

![[Pasted image 20261110143131.png]]
- this shows change in transit depth as a function of wavelength
	- isolating only the atmospheric contribution $A_{H}{}$ to the total transit depth
	- bump at $1.4\text{ }\mu{}\text{m}{}$
		- bump corresponds to increase in effective transit depth
			- increase in effective size of planet at $1.4\text{ }\mu{}\text{m}{}$
		- absorption feature saying planet absorbs more light here than at other wavelengths
![[Pasted image 20261110143539.png]]
- we compare to cross sections of various species and hypothesise that the atmosphere contains water
	- wavelength dependence of the atmospheric absorption is determined by the absorption cross section of a species $\sigma{}{}$
		- this is related to opacity $\kappa{}{}$ as
$$
n\sigma{}_{\lambda{}}= \kappa{}_{\lambda{}}
$$






# Related