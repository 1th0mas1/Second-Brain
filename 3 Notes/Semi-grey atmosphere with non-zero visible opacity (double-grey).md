---
old: false
Tags:
  - w-ing
Index: 12.1
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 2
---
up: [[Atmospheres and Oceans.base]]

# Semi-grey atmosphere with non-zero visible opacity (double-grey)

- in [[Approximate radiative transfer equations]] we neglected absorption of light coming from star
	- real atmospheres absorb starlight in visible and ultraviolet
	- if absorption is sufficiently strong then thermal inversion layer can form
- consider modified semi-grey two-stream plane-parallel atmosphere
	- allow for absorption at both incoming stellar (visible and UV) and thermal (infrared) wavelengths
	- assume absorption coefficients:
		- $k_{V}{}$ is constant across incoming starlight
		- $k_{IR}{}$ is constant across the IR spectrum
	- model is *double-grey* as we assume atmosphere is grey in both incoming starlight and outgoing thermal diffuse emission
- start with a statement of top of atmosphere energy balance
$$
F_{\text{tot}}(z) = - F_{V}(z)+F_{IR} = 0
$$
- where $F_{V}{}$ is net stellar direct beam flux and $F_{IR}{}$ is the net diffuse IR flux
- treating direct beam alone (no scattering) we can say
$$
F_{V} = F_{S}e^{-\tau{}_{V}/\bar{\mu{}}_{V}}
$$
- where $F_{S}{}$ is the incoming top-of-atmosphere stellar flux, $\tau{}_{V}{}$ is the optical depth at visible wavelengths, and $\bar{\mu{}}_{V}{}$ is the cosine of the mean angle from vertical at which sunlight enters
- to start with the two stream equation for diffuse thermal IR flux (written in grey form)
$$
\begin{align}
-\frac{dF}{d\tau{}^{*}} + 2\pi{} \bar{I}  &  = 2\pi{} B  \\
2\pi{}\frac{d\bar{I}}{d\tau{}^{*}} &  = F 
\end{align}
$$
- take the derivative of the first equation and we find
$$
-\frac{d^{2}F}{d\tau{}^{*2}}+2\pi{} \frac{d\bar{I}}{d\tau{}^{*}} = 2\pi{} \frac{dB}{d\tau{}^{*}}
$$
- we plug this into the second equation
$$
-\frac{d^{2}F}{d\tau{}^{*2}}+F = 2\pi{} \frac{dB}{d\tau{}^{*}}
$$
- because $F_{V}{}$ is specified we already know what $F{}$ is
$$
F=F_{IR} = F_{V} = F_{S}e^{-\tau{}_{V}/\bar{\mu{}}_{V}}
$$
- we first need to convert $\tau{}_{V}{}$ to $\tau{}^{*}{}$
$$
\begin{align}
d\tau{}_{V} &  = - \bar{\mu{}}_{V} k_{V} dz \\
d\tau{}^{*}  & = - \bar{\mu{}} k_{IR}dz  \\
\to{} \tau{}_{V}  & = \frac{\bar{\mu{}}_{V}}{\bar{\mu{}}}\frac{k_{V}}{k_{IR}}\tau{}^{*}
\end{align}
$$
- thus we can write
$$
F_{IR} = F_{S}e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})}
$$
- plugging into our equation we see
$$
 - \frac{k_{V}^{2}}{\bar{\mu{}}^{2}k_{IR}^{2}}F_{S}e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})} + F_{S}e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})} = 2\pi{} \frac{dB}{d\tau{}^{*}}
$$
- rearranging we write
$$
\pi{} \frac{ dB}{d\tau{}^{*}} = \frac{F_{S}}{2} \left( - \frac{k_{V}^{2}}{\bar{\mu{}}^{2}k_{IR}^{2}}+1 \right)e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})}
$$
- we can now integrate from $0{}$ to $\tau{}^{*}{}$ to see
$$
\begin{align}
\pi{}[B(\tau{})-B(0)] & = \frac{F_{S}}{2}\left( -\frac{k_{V}^{2}}{\bar{\mu{}}^{2}k_{IR}^{2}}+1 \right) \left( -\frac{\bar{\mu{}}k_{IR}}{k_{V}} \right) \left[ e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})} \right] ^{\tau{}^{*}}_{0} \\
 & = \frac{F_{S}}{2}\left( \frac{k_{V}}{\bar{\mu{}}k_{IR}}-\frac{\bar{\mu{}}k_{IR}}{k_{V}} \right) \left[ e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})}-1 \right] 
\end{align}
$$
- we can now use top boundary condition to determine $B(0){}$
	- top boundary condition (at $\tau{}^{*}=0{}$) is $F^{+} = F_{S}{}$ (outgoing diffuse IR flux equals incoming stellar flux)
- now relate to $B{}$ using first grey equation
$$
-\frac{dF}{d\tau{}^{*}} + F^{+}+F^{-} = 2\pi{}B
$$
- substituting in for $F{}$
$$
F_{S} \frac{k_{V}}{\bar{\mu{}}k_{IR}}e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})}+F^{+}+F^{-} = 2\pi{} B
$$
- evaluating at $\tau{}^{*} = 0{}$ we find
$$
F_{S} \frac{k_{V}}{\bar{\mu{}}k_{IR}} + F_{S} = 2\pi{} B(0)
$$
- thus
$$
\pi{} B(0) = \frac{F_{S}}{2}\left( 1+\frac{k_{V}}{\bar{\mu{}}k_{IR}} \right)
$$
- if we plug in our expression for $\pi{} B(0){}$ we find
$$
\pi{} B(\tau{}^{*}) = \frac{F_{S}}{2}\left( 1 + \frac{k_{V}}{\bar{\mu{}}k_{IR}}\right)+ \frac{F_{S}}{2}\left( \frac{k_{V}}{\bar{\mu{}}k_{IR}} - \frac{\bar{\mu{}}k_{IR}}{k_{V}} \right) \left[ e^{-k_{V}\tau{}^{*}/(\bar{\mu{}}k_{IR})}-1 \right]  
$$
- define $\gamma{} \equiv k_{IR}/k_{V}{}$ we can more simply express
$$
\pi{}B(\tau{}^{*}) = \frac{F_{S}}{2}\left( \frac{1}{\bar{\mu{}}\gamma{}} - \bar{\mu{}}\gamma{} \right) e^{-\tau{}^{*}/(\bar{\mu{}}\gamma{})}+\frac{F_{S}}{2}(1+\bar{\mu{}}\gamma{})
$$
- we can use $T=(\pi{}B/\sigma{})^{1/4}{}$ we solve for $T(\tau{}^{*}){}$
$$
T = \left[  \frac{F_{S}}{2\sigma{}} \left( \left( \frac{1}{\bar{\mu{}}\gamma{}} -\bar{\mu{}}\gamma{} \right)  e^{-\tau{}^{*}/(\bar{\mu{}}\gamma{})}+1+\bar{\mu{}}+\gamma{}\right) \right]^{1/4}
$$
- assuming for simplicity $\bar{\mu{}} \approx{} 1{}$ we get temperature profile
$$
\boxed{T = \left[ \frac{F_{S}}{2\sigma{}}\left( \left( \frac{1}{\gamma{}} - \gamma{} \right) e^{\tau{}^{*}/\gamma{}}+1+\gamma{} \right)  \right] ^{1/4}}
$$
- we can also use the effective temperature $T_{e}=(F_{S}/\sigma{})^{1/4}{}$
$$
T=\frac{T_{e}}{2^{1/4}}\left( \left( \frac{1}{\gamma{}}-\gamma{} \right) e^{-\tau{}^{*}/\gamma{}}+1+\gamma{} \right) ^{1/4}
$$
- there are three main types of profiles, depending on value of $\gamma{}{}$
	1. $\gamma{}\gg 1{}$: this is the greenhouse limit ($k_{IR}\gg k_{V}{}$)
		- temperature at depth is much warmer than effective temperature $T = (T_{e}/2^{1/4})(1+\gamma{})^{1/4} \approx{} T_{e}(\gamma{}/2)^{1/4}{}$
		- temperature profile approximately isothermal at $\tau{}^{*}\gtrsim \gamma{}{}$
			- little sunlight penetrates so not much IR flux needs to be transported
	2. $\gamma{} = 1{}$: this is an isothermal profile with $T=T_{e}{}$
	3. $\gamma{} \ll 1{}$: this is anti greenhouse limit with $k_{IR}\ll k_{V}{}$
		- starlight absorbed at higher altitudes than IR escapes to space
			- thermal inversion induced
		- peak temp of inversion layer (stratosphere) reached when $\tau{}_{V} \sim 1{}$ corresponding to $\tau{}_{IR}\sim \gamma{}{}$
		- temperature of inversion temperature can greatly exceed effective
			- low pressure regions are optically thin to infrared radiation and thus inefficiently radiates to space
![[Pasted image 20261121161541.png]]

## Application to exoplanet emission spectra

![[Pasted image 20261121161635.png|416]]
- example thermal emission spectrum of ultra hot Jupiter exoplanet WASP-18b
	- find thermal emission features of water vapour
		- implies thermal inversion hence $\gamma{} < 1{}$ limit
	- retrievals find strong support of this


# Related