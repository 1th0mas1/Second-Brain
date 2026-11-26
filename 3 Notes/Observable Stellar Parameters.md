---
old: false
Tags:
  - w-ing
Index: 1
Class:
  - Astrophysics
Topics:
  - Stars and galaxies
---
up: [[Astrophysics.base]]

# Observable Stellar Parameters

## Sun as a star

- Sun is our benchmark for understanding all stars
![[Pasted image 20261113155431.png|362]]
- when measuring stars we measure in terms of suns properties

### Two defining properties of stars

- two properties define the structure and evolution of stars
	1. mass
	2. chemical composition
- given both we can accurately compute using law of physics
- chemical composition is approximately same for all stars in a given region of space
	- mass is the key parameter
![[Pasted image 20261113155636.png]]
- different mass stars have different internal structures:
	- small mass stars are fully convective
	- stars around suns mass are radiative at core in a convective envelope
	- large mass stars have convective core surrounded by a radiative envelope

### Intrinsic properties of stars

- **luminosity** - the key intrinsic property i.e. the energy produced in the core
- **radius** the size of the photosphere
- **surface temperature** - the temperature we observe, determines the shape of observed spectrum
- **chemical composition** - drives stellar evolution

## Apparent properties and stellar distances

### Apparent properties of stars

- the *distance* is needed to know the absolute energy production
	- from the luminosity we receive
- the total luminosity of a star of radius $R_{s}{}$ with surface flux density $F_{\lambda{}}{}$ is
$$
L_{s} = \int_{0}^{\infty } L_{\lambda{}} d\lambda{} = 4\pi{} R_{s}^{2}\int_{0}^{\infty } F_{\lambda{}}d\lambda{}
$$
- astronomers measure at Earth's surface distance $D{}$ away
![[Pasted image 20261113160344.png|450]]
$$
f_{\lambda{}} = \left( \frac{R_{s}}{D} \right)^{2} F_{\lambda{}}
$$
- ie intensity follows inverse square law
- we also need to correct for
	- absorption by the Earth's atmosphere
	- absorption in the interstellar medium

### Measuring stellar distances: trigonometric parallax

- most reliable method for calculating distance
- parallax is apparent motion of nearby object with respect to distant ones
![[Pasted image 20261113160541.png|318]]
- use the Earth's orbit as a baseline over six month
$$
\tan \theta{} \approx{} \theta{} \approx{} \frac{1 \text{ AU}}{D} \to{} D = \frac{1\text{ AU}}{\theta{}}
$$
- the *parsec* is the distance $D{}$ at which $p =1 \text{ arcsec}{}$ with $1\text{ pc}\approx{} 3\times 10^{16}m\approx{} 3\text{ lyr}{}$
- hence the **distance in parsecs** is
$$
D = \frac{1}{p}\text{ with }p\text{ in arcsec}
$$

### The Gaia distance-measuring spacecraft

- gaia provides
	- sky positions, parallaxes and proper motions for 1.5 billion stars
	- radial velocities for a few $10^{6}{}$ stars
	- a parallax error of $10\text{ }\mu{}\text{arcsec}{}$

### What Gaia actually observes

- parallax is not directly observed by itself
	- observe a *combination* of the parallax (due to motion of earth)
	- the proper motion (due to the stars orbit in the Milky Way)
	- and the wobbles caused by planets around the star
- time-dependent model is needed to extract parallax

### Stellar proper motion

- for reference the circular velocity at the sun is $v_{\odot{}c}= 236\text{ km s}^{-1}{}$
- the 3D velocity of a star is
$$
v = \sqrt{ v_{t}^{2}+v_{r}^{2} }
$$
	- where the tangential velocity $v_{t}{}$ is obtained from proper motion $\mu{}{}$
$$
\boxed{v_{t} = 4.74\mu{}D}\quad{}(v_{r}\text{ in km s}^{-1},\text{ }\mu{}\text{ in arcsec yr}^{-1},\text{ }B\text{ in pc})
$$
- and the radial velocity $v_{r}{}$ is obtained via the doppler shift (for $v \ll c{}$)
$$
\frac{v_{r}}{c} = \frac{\lambda{}-\lambda{}_{0}}{\lambda{}_{0}}
$$
![[Pasted image 20261113162617.png]]

## Magnitude systems and extinction

### Apparent and absolute magnitudes

- the magnitude difference between two objects of brightness $b_{1}{}$ and $b_{2}{}$ is defined as
$$
m_{2}- m_{2} = 2.5 \log (b_{1}/b_{2})
$$
	- a difference of $5\text{ mag}{}$ corresponds to a factor $100{}$ in brightness
- we have two systems for magnitude zero point
	- standard stars in the *Vega system*: $m_{\text{Vega}} = 0{}$ in all filters; or
	- a standard flux in the *AB system*: $m_{\text{AB}}=0{}$ so $f_{\nu{}} = 3631\text{ Jy}{}$
		- where $1\text{ Jy}\equiv 10^{-26}W\text{ m}^{-2}\text{Hz}^{-1}{}$
![[Pasted image 20261113164746.png|556]]

### Magnitude system and colours

- total luminosity $L{}$ (over all wavelengths) is not directly measurable
	- real observations use filters
	- main systems are:
		- Johnson (UBVRI)
		- Sloan Digital Sky Survey SCSS (ugriz)
- **the stellar colour is the difference of two magnitudes** eg B-V
![[Pasted image 20261113165132.png]]

### Interstellar extinction

- interstellar dust grains absorb and scatter starlight
- little absorption when $\lambda{} \gg L{}$ (the dust-grain size)
	- blue light is absorbed more than red light
	- spectrum is both *dimmed* and *reddened*
- visual extinction $A_{V}{}$ is measured in magnitudes
	- varies from $0{}$ to $30{}$
- extinction is wavelength dependent
![[Pasted image 20261113165416.png]]
- varies between different environments

### Absolute and bolometric magnitudes

- **the absolute magnitude M is the apparent magnitude the object would have at $D{}=10\text{ pc}$ **
	- from the inverse square law the *distance modulus* is
$$
m-M = 2.5\log\left( \frac{D}{10\text{ pc}} \right) ^{2} = 5\log D - 5
$$
		- this relates apparent brightness (how bright appears on earth) to absolute
- **bolometric magnitude** is absolute magnitude integrated over all wavelengths
	- for the sun $M_{\odot{}}^{\text{bol}} = 4.72{}$
	- **Bolometric correction** is
$$
\text{BC} \equiv M_{\text{bol}}-M_{V}
$$
		- where $M_{V}{}$ is the visual magnitude
- this is a function of colour so in summary
$$
M_{\text{bol}} = M_{V} +\text{BC} - A_{V}
$$
	- $A_{V}{}$ is the visual extinction

## Black-body radiation and stellar temperatures

### Black body at different temperatures

- for increasing temperature
	- the peak wavelength shifts to the blue
	- the flux is strongly increased for hotter stars

### Black-body radiation laws

- **Wien's law** before Planck's:
$$
\lambda{}_{\text{max}} = \frac{2.9 \times 10^{6}\text{ nm K}}{T}
$$
- **Stefan-Boltzmann law** before Planck's:
$$
F=\sigma{} T^{4}
$$
- **Planck's law** (includes both)
$$
B_{\lambda{}}(\lambda{},T) = \frac{2hc^{2}}{\lambda{}^{5}} \frac{1}{e^{hc/(\lambda{} k_{B}T)}-1}
$$




# Related