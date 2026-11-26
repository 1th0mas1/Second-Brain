---
old: false
Tags:
  - w-ing
Index: 14.2
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 3
  - Spectral line formation
---
up: [[Atmospheres and Oceans.base]]

# Spectral lines and broadening

- now study spectral lines in planetary atmosphere
![[Pasted image 20261122112911.png|385]]
- see a collection of infrared spectra of planetary atmospheres
	- note diversity of spectra
	- rocky planets have a strong CO2 feature
		- earth also has a strong ozone absorption
	- giant planets have a panoply of other strong IR absorbers
		- includes ammonia, methane, hydrogen (collision induced)
		- Titan's spectra is dominated by organics

## Description of spectral lines

- spectra of molecules is formed by vibration-rotation bands
	- as shown in CO and CO2
![[Pasted image 20261122113451.png|397]]
- molecular spectra transitions are often referred to as having bands in *branches*
	- named O, P, Q, R, S corresponding to transitions in rotational quantum numbers $\Delta{}J = -2,-1,0,+1,+2{}$
	- note these bands at higher temperature
		- follow Boltzmann distribution as fraction of states given by $e^{-E/k_{B}T}{}$
			- higher temperature there are more higher-energy states and distribution spreads
- which of branches P, Q, R does CO hae?
	- CO does not have Q branch as its diatomic so $\Delta{}J = \pm 1{}$
- absorption coefficient $k_{G}{}$ for a spectral line of substance G is typically described mathematically as
$$
k_{G}(\nu{},p,T) = \frac{S}{\gamma{}} f\left( \frac{\nu{}-\nu{}_{c}}{\gamma{}} \right)
$$
- S is line intensity, $\nu{}_{c}{}$ is frequency of line centre, $\gamma{}{}$ is line full-width at half maximum, and f is a function of non dimensional argument $\Delta{} \nu{}/\gamma{}{}$ (normalised so integral over all frequencies is 1)
	- $\int k_{G}d\nu{} = S{}$
	- later on when we have $f_{L}{}$ we need to normalise $f(x) = \gamma{} f_{L}(\gamma{}x){}$
- area under a given spectral line remains fixed as line gets broader / narrower
	- spectral line gets taller if narrower and vice versa
- there are three processes by which lines can be broadened
	- natural broadening
	- doppler broadening
	- pressure broadening

## Intrinsic line uncertainty

- intrinsic uncertainty in line width due to heisenberg uncertainty principle
$$
\Delta{}\nu{} \Delta{} t = \frac{1}{2\pi{}}
$$
- thus line broadening in frequency is $\Delta{} \nu{} = 1/(2\pi{} \Delta{} t){}$
- this is often termed 'natural' broadening as it happens in absence of other broadening processes
	- natural broadening described by **Lorentz profile** here written for non-dimensional $f_{N}{}$ introduced above
$$
f_{N}(\nu{}-\nu{}_{0}) = \frac{1}{\pi{}}\frac{\gamma{}_{N}}{(\nu{}-\nu{}_{0})^{2}+\gamma{}_{N}^{2}}
$$
- here $\gamma{}_{N}{}$ is FWHM from natural broadening scaling as $\gamma{} \sim 1/(2\pi{}t){}$ where $t{}$ is the radiative lifetime

## Doppler broadening

- broadening arises from difference in thermal velocities of particles shifting their relative line frequencies
- we recall the doppler shift for small speed $v{}$ can be expressed as
$$
\nu{} = \nu{}_{0}\left( 1\pm \frac{v}{c} \right) 
$$
- assume distribution of molecular speeds along line of sight is given by maxwell-boltzmann distribution
	- implies speed distribution $P(v)dv \propto \exp\left( -mv^{2}.(2k_{B}T) \right){}$
- we substitute Doppler shift into Maxwell-Boltzmann relation
	- express normalised doppler broadening function $f_{D}{}$
$$
f_{D}(\nu{}-\nu{}_{0}) = \frac{1}{\gamma{}_{D}\sqrt{ \pi{} }}e^{-\frac{(\nu{}-\nu{}_{0})^{2}}{\gamma{}_{D}}}
$$
- where the line width
$$
\gamma{}_{D} = \nu{}_{0}\sqrt{ \frac{2k_{B}T}{mc^{2}} } = \frac{\nu{}_{0}}{c}\sqrt{ 2RT }
$$
- here $\gamma{}_{D}{}$ is the standard deviation (not FWHM) as Doppler broadening is Gaussian
	- to get FWHM you get $\gamma{}_{D}\sqrt{ \ln2 }{}$
- we see relative shape of Gaussian vs Lorentz (doppler is the tall one)
![[Pasted image 20261122163000.png|378]]
- a further line combines Doppler and Lorentz profile
	- known as **Voigt profile**
$$
f_{V}(\nu{}-\nu{}_{0}) = \frac{1}{\gamma{}_{D}\sqrt{ \pi{} }}K(x,y)
$$
- where
$$
K(x,y) = \frac{y}{2}\int_{-\infty }^{\infty } \frac{1}{y^{2}+(x-t)^{2}\exp(-t^{2})}dt
$$
- where $t = (\nu{}-\nu{}')/\gamma{}_{D}{}$, $y=\gamma{}_{N}/\gamma{}_{D}{}$ and $x= (\nu{}-\nu{}_{0})/\gamma{}

## Pressure broadening

- pressure broadening (also known as collision broadening) is due to collision between particles
- normalised **pressure broadening** follows Lorentz profile
$$
f_{L}(\nu{}-\nu{}_{0}) = \frac{1}{\pi{}} \frac{\gamma{}}{(\nu{}-\nu{}_{0})^{2}+\gamma{}^{2}}
$$
- here $\gamma{}{}$ is half width of the line at half maximum, scales with pressure and temperature
$$
\gamma{} = \gamma{}_{0} \frac{p}{p_{0}}\left( \frac{T_{0}}{T} \right) ^{n}
$$
- where the subscript refers to standard $T_{0}=237\text{ K}{}$ and $p_{0} = 1013\text{ mbar}{}$ and $n \approx{} 0.5{}$
	- absorption coefficients for species undergoing pressure broadening will scale with pressure

## Transmission function

- by integrating two-stream equations for the upward and downward flux
	- one can denote the *transmission function*
$$
\mathcal{T}_{\nu{}}(p_{1},p_{2}) = e^{-|\tau{}_{\nu{}}(p_{1})-\tau{}_{\nu{}}(p_{2})|}
$$
- this represents proportion of incident energy flux at a given frequency that is transmitted through a layer of atmosphere from $p_{1}{}$ to $p_{2}{}$
	- we can thus write transmission function for isolated line with half width $\Delta{}{}$
$$
\mathcal{T}(p_{1},p_{2}) = \int_{\nu{}_{0}-\Delta{}/2}^{\nu{}_{0}+\Delta{}/2}e^{-\tau{}(\nu{},p_{1},p_{2})}d\nu{}
$$
- in weak line limit with $\tau{} \ll 1{}$ along entire path
$$
\mathcal{T} \approx{} \int_{\nu{}_{0}-\Delta{}/2}^{\nu{}_{0}+\Delta{}/2}(1-\tau{}(\nu{},p_{1},p_{2}))d\nu{} = \Delta{} - Sl_{w}
$$
- where $S{}$ is the line intensity as $l_{w}{}$ is weighted path defined as
$$
l_{w}\equiv \frac{1}{g\cos \theta{}} \int_{p_{2}}^{p_{1}}q(p)dp
$$
- where $g{}$ is gravity and $q(p){}$ is the concentration of the absorber
	- quantity $Sl_{w}{}$ is known as the *equivalent width* of the line
- in strong line limit, transmission is zero near the line centre
	- all transmission occurs out of the wings
- we can replace line shape by its far tail form
- assuming a Lorentz line shape then the optical depth
$$
\tau{}(\nu{},p_{1},p_{2}) = - \frac{1}{g\cos \theta{}} \int_{p_{1}}^{p_{2}} \frac{S}{\pi{}}\frac{\delta{}}{(\nu{}-\nu{}_{0})^{2}}q(p)dp = \frac{S}{\pi{}}\frac{\delta{}_{0}}{(\nu{}-\nu{}_{0})^{2}}l_{p}
$$
- where $l_{p}{}$ is the pressure-weighted path defined as
$$
l_{p} \equiv \frac{1}{g\cos \theta{}}\int_{p_{2}}^{p_{1}} \frac{p}{p_{0}}q(p)dp
$$
- insert this into expression for transmission function
$$
\mathcal{T}(p_{1},p_{2}) \approx{} \int_{\nu{}_{0}-\Delta{}/2}^{\nu{}_{0}+\Delta{}/2} \exp\left[ -\frac{S}{2}\frac{\delta{}_{0}}{(\nu{}-\nu{}_{0})^{2}}l_{p} \right] d\nu{} \approx{} \Delta{} - 2 \sqrt{ 2\delta{}_{0}l_{p} }
$$
- in strong-line transmission function expression below the term $2\sqrt{ S\delta{}_{0}l_{p} }{}$ is now strong-line *equivalent width*
- we find the band-averaged transmission is not exponential in path


# Related