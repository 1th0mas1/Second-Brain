---
tags:
  - w-ing
Class:
  - Atmospheres and Oceans
Date: 2026-11-11
Topics:
Index: 9
---




# Overview

- radiative equilibrium is when there is no net radiative heating
$$
\underline{\nabla}\cdot{}\underline{F} = 0
$$
---
- treat stellar flux as
	1. direct stellar beam - focused over limited $d\Omega{}{}$ , $F_{\nu{},*}=I_{\nu{},*}d\Omega{}_{*}{}$
	2. diffuse stellar radiance - typically what we solve for (scattered sunlight and infrared thermal emission), over broad range of $d\Omega{}{}$
- consider extinction of beam
$$
F_{\nu{},*} = F_{\nu{},*}(0)e^{\int \frac{e_{\nu{}}\rho{}}{\mu{}_{*}}dz}
$$
- not considering scattering - makes things a lot more complicated
	- when we say $s_{\nu{}} = 0{}$ implies there is no diffuse stellar light
		- implies that only need to calculate thermal diffuse radiance
- ---
- semi-grey means atmosphere is transparent to starlight
	- all starlight reaches surface
		- so only need to consider outgoing radiation and how it interacts with atmosphere
	- we assume $k_{\nu{}} = \text{constant}{}$ for thermal diffuse radiance
		- we can get rid of $\nu{}{}$ ie $k{}$ as no frequency dependent
	- semi grey because transparent in optical and non-transparent in thermal
- now we assume $\partial{}F/\partial{}z = 0{}$
	- balance not just at top of atmosphere but throughout atmosphere
$$
F_{T} -F_{S} = 0
$$
- we can drop subscripts as doesn't depend on wavelength anymore
$$
\frac{d}{d\tau{}^{*}}(F^{+}+F^{-}) - F_{T} = 0
$$
- integrate $F^{+}+F^{-} = F_{T}\tau{}^{*}+\text{const}{}$
	- we know at top of atmosphere outgoing $F^{+}(\tau{}^{*}=0) = F_{T}{}$ and $F^{-}(\tau{}^{*}=0)=0{}$ as not considering direct only diffuse
- we thus find
$$
T= \left[ \frac{F_{T}}{2\sigma{}}(1+\tau{}^{*}) \right] ^{1/4}
$$
- goes to constant at $\tau{}^{*}= 0{}$ this ends up being skin temperature
- when we consider the ground temperature providing upward flux
$$
T_{g} = \left[ \frac{F_{T}}{2\sigma{}}(2+\tau{}^{*}_{\text{surf}}) \right]^{1/4} 
$$
	- means there is some boundary layer with high temperature contrast

# Notes



# Related

