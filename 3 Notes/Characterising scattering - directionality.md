---
old: false
Tags:
  - w-ing
Index: 15.2
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 3
  - scattering
---
up: [[Atmospheres and Oceans.base]]

# Characterising scattering - directionality

## Scattering angles

![[Pasted image 20261122182414.png|548]]
- we see two angles relevant for the problem
	- propagation angle $\theta{}{}$ is angle that the spectral irradiance $I{}$ is travelling on
- meanwhile the scattering angle $\Theta{}{}$ is the angle at which a given particle scatters the beam from incoming radiance $I_{\text{inc}}{}$ a scattered radiance $I_{\text{sca}}{}$

## Phase function

- phase function describes change in direction of incident intensity relative to outgoing intensity
	- this is effectively the 3D scattering probability
- phase function is a function of scattering angle $\Theta{}{}$ and is normalised such that
$$
\frac{1}{4\pi{}}\int_{\Omega{}}P(\Theta{})d\Omega{} = 1
$$
- for a spherically symmetric scattering particle, the radiance $I(\underline{\omega{}}){}$ is thus related to the incident radiance $I_{0}{}$ as
$$
I(\underline{\omega{}}) = I_{0} \frac{\chi{}_{\text{scat}}}{4\pi{} r^{2}}P(\Theta{})
$$
- the direction of outwelling radiance depends only on scattering angle $\Theta{}{}$ relative to the direction of the incident beam
- phase function for isotropic scattering $P(\Theta{})=1{}$ as the scattering radiation is distributed uniformly over all angles

## Asymmetry factor

- the asymmetry factor defines how anisotropic scattering is and is defined as
$$
g \equiv \frac{1}{4\pi{}}\int_{\Omega{}}P(\Theta{})\cos \Theta{}d\Omega{}
$$
- thus if scattering is isotropic (ie $P(\Theta{})=1{}$) then asymmetry parameter $g=0{}$
- $g{}$ varies between $-1{}$ and $1{}$ and is positive for forward scattering and negative for backward scattering
	- if scattering is purely forward $g=1{}$ or if it is purely backward $g=-1{}$

## Rayleigh scattering

- Rayleigh scattering theory applies to molecules or any particles that is *much* smaller than the wavelength of light
- the *Rayleigh scattering* cross section is
$$
\chi{}_{\text{scat}} = \frac{128 \pi{}^{5}}{3}\frac{\alpha{}_{p}^{2}}{\lambda{}^{4}}
$$
- where $\lambda{}{}$ is wavelength, $\alpha{}_{p}{}$ is the polarizability, related to ratio of electric field to the induced dipole moment
$$
\alpha{}_{p} = \frac{ 3}{4\pi{} n}\left( \frac{m^{2}-1}{m^{2}+2} \right)
$$
- where $n{}$ is the number density of Rayleigh scatterers and $m{}$ is the average refractive index of these scatterers
- in general the Rayleigh scattering cross-section is strongly dependent on wavelength
	- short wavelength scattering much more strongly than longer wavelengths following $\chi{}_{\text{scat}}\propto \lambda{}^{-4}{}$
- the phase function for Rayleigh scattering is
$$
P(\Theta{}) = \frac{3}{4}(1+\cos^{2}\Theta{})
$$

## Mie scattering

- Mie theory provides the scattering and absorption efficiencies $Q_{\text{scat}}{}$ and $Q_{\text{abs}}{}$ for a particle with any radius $r{}$ relative to wavelength of light $\lambda{}{}$
	- we will not derive
- assuming particle is sphere with a uniform index of refraction $n{}$ embedded in a medium with a uniform index of refraction
	- use Maxwell's equations in and out the particle and apply continuity conditions
		- derive scattering cross section $\chi{}_{\text{scat}}{}$
$$
I(\Theta{}) = I_{0}\frac{\chi{}_{\text{scat}}P(\Theta{})}{4\pi{}r^{2}}
$$
![[Pasted image 20261123102633.png|329]]
- Mie scattering efficiencies typically peak at $r\sim \lambda{}{}$
	- at $x \to{} 0{}$ Mie scattering approaches Rayleigh limit
	- at large $c{}$ $Q_{\text{scat}} \to{} 2{}$

# Related