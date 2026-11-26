---
old: false
Tags:
  - w-ing
Index: 2
Class:
  - Astrophysics
Topics:
  - Stars and galaxies
---
up: [[Astrophysics.base]]

# Stellar Spectra, the HR Diagram, Masses and Radii

## Absorption and emission in stellar spectra

- continuous Planck spectrum comes from hot, dense interior of star
	- produce nearly blackbody continuum
- radiation passes through stars photosphere
	- atoms absorb photons of certain wavelengths
		- causing *absorption lines* in the stellar spectrum
- atmosphere in hot outer atmosphere of some stars may also emit photons
	- this causes *emission* lines
![[Pasted image 20261115131631.png|580]]

### Stellar spectral classes

- strength of absorption lines changes systematically from star to star
![[Pasted image 20261115131752.png|422]]
- original alphabetic classes were based on appearance of spectra
- later recorded after physical understanding was achieved giving sequence
	- **OBAFGKM**
	- mnemonic 'Oh Be a Fine Guy/Girl Kiss Me'

### Spectra of the spectral classes

- temperature decreases with class (from O to M)
- early spectral types are close to black body
- later types dominated by absorption lines

## Thermal equilibrium: the Maxwell-Boltzmann, Boltzmann and Saha equations

- thermal equilibrium is approximately true at a fixed radius inside a star
	- at equilibrium the number density of particles with $[v,v+dv]{}$ follow Maxwell-Boltzmann distribution
$$
n_{v}dx = n\left( \frac{m}{2\pi{} k_{B}T} \right) ^{3/2}e^{-mv^{2}/2k_{B}T} 4 \pi{} v^{2}dv
$$
- average kinetic energy is $\langle E_{\text{kin}} \rangle{} = (3/2) k_{B}T$ here $k_{B}T{}$ is the *characteristic thermal energy* of the gas
- the most probable speed is
$$
v_{\text{mp}} = \left( \frac{2k_{B}T}{m} \right)^{1/2} 
$$
![[Pasted image 20261115132435.png|478]]

### Boltzmann equation for energy levels

- in thermal equilibrium the relative number of atoms in each state is Boltzmann equation
$$
\frac{N_{b}}{N_{a}} = \frac{g_{b}}{g_{a}}e^{-(E_{b}-E_{a})/k_{B}T}
$$
	- here $g{}$ is the multiplicity (statistical weight) of the level
		- i.e. how many electrons one can put in level before violating Pauli exclusion
		- for hydrogen atom $g_{n} = 2n^{2}{}$
![[Pasted image 20261115132942.png|492]]

### Saha equation for ionistation

- in equilibrium the ionisation rate equals the recombination rate
$$
X \leftrightarrow X^{+}+e^{-}
$$
- ratio of number of atoms adjacent ionisation states $i+1{}$ to those in stage $i{}$ is given by **Saha equation**
$$
\frac{N_{i+1}}{N_{i}} = \frac{2Z_{i+1}}{n_{e}Z_{i}}\left( \frac{2\pi{} m_{e}k_{B}T}{h^{2}} \right) ^{3/2} e^{-\chi{}_{i}/k_{B}T}
$$
- here we have:
	- $Z_{i}{}$ is the partition function
	- $n_{e}{}$ is the electron number density
	- $\chi{}_{i}{}$ is the ionisation energy
- for the H atom there is only one electron:
	- atmos is either neutral $Z_{I}{}$ or ionised $Z_{II}{}$

## Emission nebulae: Balmer lineas in star-forming regions

- in star-forming regions, UV photons from hot young stars ionise the surrounding gas
	- recombining and subsequently decaying electrons re-emit photons in the balmer lines
		- produces characteristic red $H\alpha{}{}$ flow of emission nebulae

## Line strengths and temperature

### Boltzmann + Saha explain the Balmer peak

- Balmer absorption lines arise from H atoms in $n=2{}$ level
- for strong Balmer lines
	- want a high T to push H atoms into the $n=2{}$ level (boltzmann)
	- but when T is too high H is ionised (saha)
- most neutral H is in $n=1,2{}$ which implies $N_{I} \approx{} N_{1}+N_{2}{}$ so
$$
\boxed{\frac{N_{2}}{N_{\text{tot}}}= \frac{N_{2}}{N_{1}+N_{2}}\times \frac{N_{I}}{N_{\text{tot}}}}
$$
- first factor is given by the Boltzmann equation, and the second is by the Saha equation
- peak of Balmer lines is a compromise between Boltzmann and Saha equation
	- too cold and all H is in the ground state
	- too hot and all H is ionised
- peak occurs near $T \approx{} 10^{4} \text{ K}{}$

### Strength of absorption lines vs temperature

- similar reasoning as for balmer applies to the other species
- each line peaks at characteristic temperature
	- this explains the empirical temperature dependence of the spectral types
![[Pasted image 20261115155501.png|457]]

## The Hertzsprung-Russell diagram

- the Hertzsprung-Russell (HR) diagram
![[Pasted image 20261115155637.png|287]]
- is fundamental to understanding stellar evolution
- relates temperature and luminosity
- most stars lie on a tight **main sequence**
- along main sequence fainter stars are colder

## Chemical composition of stars





# Related