---
old: false
Tags:
  - w-ing
Index: 9.3
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 1
---
up: [[Atmospheres and Oceans.base]]]

# Application of Beer's law - slant vs. normal optical path

- we can apply Beer’s law to transmission geometry
	- propagation of slant rays through an atmosphere
		- relevant for exoplanet observations
	- we can ignore atmospheric emission contributions to transit depth
	- this allows us to relate observed flux definition to an optical path and thus a region in the atmosphere that is probed via transmission spectroscopy
		- given regions with ${\tau{}}>1{}$ are opaque to transmitted starlight
	- consider a *slant* optical path through the atmosphere with optical depth $\tau{}{}$
		- slant optical path is significantly larger than the optical depth
![[Pasted image 20261110130510.png]]
- recall isothermal atmosphere in hydrostatic equilibrium has a dependence of pressure $p{}$ and equivalently number density $n{}$ on height above a given level $z_{0}{}$
$$
\begin{align}
p(z) &  = p(z_{0})\exp\left( -\frac{z-z_{0}}{H} \right)  \\
n(z)  & = n(z_{0})\exp\left( -\frac{z-z_{0}}{H} \right) 
\end{align}
$$
- where $H=RT/g{}$ is pressure scale height
	- equal to density scale height for isothermal atmosphere
$$
a^{2}+x^{2} = (a+z)^{2} = a^{2}+2az+z^{2}
$$
- if we say $2az \gg z^{2}{}$ (atmosphere is thin relative to planetary radius)
	- then $z=x^{2}/2a{}$ and so we may write
$$
n(x) = n_{0}\exp\left( -\frac{x^{2}}{2aH} \right)
$$

- we may then integrate dependence over $x{}$ to find integrated density $N_{H}{}$ from horizon to horizon
$$
 N_{H} = \int_{-\infty }^{\infty } n(x)dx = n_{0}\frac{1}{2} \sqrt{ \pi{} }\sqrt{ 2aH } \text{ erf } \left.\left( \frac{x}{\sqrt{ 2aH }} \right) \right|^{\infty }_{\infty } = n_{0}\sqrt{ 2\pi{} a H }
$$
- the ratio of horizontally integrated density to the vertically integrated density equal to ratio of the horizontal to vertical optical path
$$
\frac{N_{H}}{N_{V}} = \frac{\tau{}_{H}}{\tau{}_{V}} = \sqrt{ \frac{2\pi{} a}{H} }
$$
- as $a\gg H{}$ this value is much larger than one



# Related