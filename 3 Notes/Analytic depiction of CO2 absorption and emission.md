---
old: false
Tags:
  - w-ing
Index: 16.4
Class:
  - Atmospheres and Oceans
Topics:
  - Climate sensitivity
---
up: [[Atmospheres and Oceans.base]]

# Analytic depiction of CO2 absorption and emission

- work to develop an analytic estimate of value stated above for forcing a CO2 doubling $\mathcal{F}_{2\times}\approx{}4\text{ W m}^{-2}{}$
	- leverage 'simple spectral models' that describe frequency dependence of the mass absorption coefficient of a given greenhouse gas
- mass absorption coefficient of CO2 as a function of wavenumber around the strongest and broadest CO2 absorption feature is shown in panel a
![[Pasted image 20261123122650.png|561]]
- ignore fine structure coefficient and fit it to
$$
k_{CO2} = k_{0}\exp\left( -\frac{|\nu{}-\nu{}_{0}|}{l} \right) 
$$
- here $k_{0}{}$ is peak absorption coefficient and $l{}$ is a spectroscopic slope that sets rate at which absorption exponentially declines from peak
- next we derive a relationship for optical depth of CO2 and apply emission level approximation to link it to emission pressure (thus temperature)
	- quickly note $\rho{}_{CO2} = q_{CO2}\rho{}{}$
	- invoking hydrostatic balance $dp = -\rho{} g dz{}$
$$
\tau{}_{CO2}(\nu{},p) = k_{CO2}(\nu{})\int_{0}^{p} \frac{p'}{p_{\text{ref}}}\frac{qdp'}{g} =  \frac{k_{CO2}(\nu{})q}{2gp_{\text{ref}}}p^{2}
$$
- due to pressure broadening $\tau{} \propto p^{2}{}$
	- as in our grey atmosphere solutions to the two-stream equations
- invoke the emission-level approximation
	- set $\tau{}_{CO2} = 1{}$ and substitute our simple spectral model for $k_{CO2}{}$
	- find the emission level as a function of wavenumber or frequency
$$
p_{e}(\nu{}) = \sqrt{ \frac{2gp_{\text{ref}}}{qk_{0}} }\exp\left( -\frac{|\nu{}-\nu{}_{0}|}{2l} \right)
$$
- we can look at a graph of what emission pressure is for each wavenumber
![[Pasted image 20261123140255.png]]
- wavenumbers with heightened CO2 have lower-pressure emission levels
	- emission follow a triangle with increases in height with increasing $q_{CO2}{}$
	- at higher $q_{CO2}{}$ the emission near the core of the CO2 band escapes to space from lower pressure than before
	- surface emission is blocked from the wings of the band
		- resulting change in width of the 'emission triangle' with $q{}$ can be expressed as
$$
\Delta{}\nu{} = l \ln \frac{q_{f}}{q_{i}}
$$
- given use of emission-level approximation we can translate the resulting emission pressure to an emission temperature
	- given the RCE temperature profile from $T_{a}(p) = T_{s}(p/p_{s})^{R\Gamma{}/g}{}$
	- given $OLR_{\nu{}} = \pi{} B(\nu{},T_{e}){}$
	- by applying the Planck function one can calculate resulting CO2 emission to space as a function of wavenumber



# Related