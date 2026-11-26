---
old: false
Tags:
  - w-ing
Index: 15.1
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 3
  - scattering
---
up: [[Atmospheres and Oceans.base]]

# Characterising scattering - key quantities

## Efficiency and extinction

- consider monochromatic beam of light with flux $F{}$ travelling in one direction
	- and consider resulting absorption by atmospheric gases as well as scattering by gases and aerosols
- define the absorption cross section, denoted $\chi{}_{\text{abs}}{}$
	- rate at which energy is taken out of the beam by absorption
- define the scattering cross section, denoted $\chi{}_{\text{scat}}{}$
	- rate at which energy is scattered into other directions
- thus rate of energy absorption is $F\chi{}_{\text{abs}}{}$ and rate of scattering into other directions $F\chi{}_{\text{scat}}{}$
	- note the absorption and scattering cross sections can be much larger than actual physical cross-section of a given particle
- define **scattering efficiency**, $Q_{\text{scat}}{}$ as ratio of scattering cross-section to actual cross-section area of scattering particle
$$
Q_{\text{scat}} = \frac{\chi{}_{\text{scat}}}{\pi{} r^{2}}
$$
- where $r{}$ is radius of the particle, similarly we describe **absorption efficiency** as
$$
Q_{\text{abs}} = \frac{\chi{}_{\text{abs}}}{\pi{} r^{2}}
$$
- total amount of light taken out of beam is called *extinction*
	- $\chi{}_{\text{ext}} = \chi{}_{\text{abs}}+\chi{}_{\text{scat}}{}$
	- $Q_{\text{ext}}= Q_{\text{abs}}+Q_{\text{scat}}{}$

## Single-scattering albedo

- single-scattering albedo is ratio of flux of incident beam lost via scattering to the net flux lost by both scattering and absorption
	- defined either for a particle or medium as a whole
- single scattering albedo for a particle defined as
$$
\omega{}_{p,0} = \frac{\chi{}_{\text{scat}}}{\chi{}_{\text{scat}}+\chi{}_{\text{abs}}} = \frac{Q_{\text{scat}}}{Q_{\text{scat}}+Q_{\text{abs}}}
$$
- for a medium as a whole, we can define the net absorption coefficient
$$
\kappa{} \equiv \sum_{i} \kappa{}_{i}q_{i}
$$
- where $q_{i}{}$ is the mass concentration of the absorber and $\kappa{}_{i} \equiv \frac{\chi{}_{\text{abs},i}}{m_{i}}{}$, where $m_{i}{}$ is the mean mass of the substance
- the single-scattering albedo for the medium as a whole is then
$$
\omega{}_{0} = \frac{\sum_{i}\frac{q_{i}\chi{}_{\text{scat}}}{m_{i}}}{\kappa{} + \sum_{i}\frac{q_{i}\chi{}_{\text{scat}}}{m_{i}}}
$$
- of course the total single scattering albedo of the medium $\omega{}_{0}{}$ depends both on the concentrations of absorbers and scatterers



# Related