---
old: false
Tags:
  - w-ing
Index: 16.1
Class:
  - Atmospheres and Oceans
Topics:
  - Climate sensitivity
---
up: [[Atmospheres and Oceans.base]]

# Radiative-convective equilibrium

## Emission temperature

- in [[Simple energy balance models]] derived simple single layer equilibrium of planetary atmosphere
	- thermal emission to space (termed outgoing longwave radiation or OLR) characterised through emission temperature $T_{e}{}$
$$
\text{OLR} = \sigma{} T_{e}^{4}
$$
- given top-of-atmosphere energy balance between absorbed incoming stellar radiation and outgoing thermal radiation (neglecting internal heat fluxes)
	- we found $T_{e}\approx{} T_{\text{eq}}\sim 255\text{ K}{}$ for earth
- larger mean surface temperature of earth of $288\text{ K}{}$ implies need for a greenhouse effect to warm surface relative to equilibrium and emission temperature

## Radiative-convective equilibrium energy balance model

- we will generalise using a radiative-convective equilibrium framework
![[Pasted image 20261123105457.png|545]]
- left hand side shows radiative processes at play
	- same as our single layer model
	- incoming stellar flux absorbed at surface
	- thermal radiation emitted from surface
	- absorption and re-emission of thermal radiation by greenhouse absorbers
- we add to energy balance convective heat flux $F_{c}{}$
	- consider moist convection driven by latent heat release
$$
\Gamma{} \equiv - \frac{dT}{dz} \approx{} 6.5 \text{ K km}^{-1}
$$
- further assume we are modelling moist adiabatic troposphere that underlies isothermal stratosphere at skin temperature
- we can express three statements of energy balance
	1. top of atmosphere: $\text{OLR} = \sigma{}T_{a}^{4} = \sigma{} T_{e}^{4}{}$
	2. surface balance: $\underbrace{S}_{=OLR}+ \sigma{} T_{a}^{4} = \sigma{} T_{s}^{4}+F_{e}{}$
	3. convective constraint: $T_{s} - T_{a} = \Gamma{} z_{a}{}$
- plugging $T_{e} = T_{a}{}$ we can see $T_{s} = T_{e}+\Gamma{} z_{a}{}$ which gives $T_{s}\approx{} 287.5{}\text{ K}$
- note we haven't used $2{}$
	- think if $F_{c}{}$ as Lagrange multiplier which changes to satisfy
- temperature in the troposphere is related to pressure as
$$
T_{a}(p) = T_{s}\left( \frac{p}{p_{s}} \right) ^{R\Gamma{}/g}
$$



# Related