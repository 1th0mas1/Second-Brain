---
old: false
Tags:
  - w-ing
Index: 11.2
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 2
---
up: [[Atmospheres and Oceans.base]]

# Approximate radiative transfer equations

-  solving generalised Schwarzschild equation ([[Solutions to Schwarzschild's equation]]) in 3D space encompassing all directions over all wavelengths is hard
	- not feasible analytically except in simplified limits
	- we will discuss approximations to radiative transfer equation to enable useful solutions

## Treatment of Solar/stellar flux

- incoming stellar radiation comes in two forms:
	1. the direct stellar beam, focused over a small range of solid angles
	2. diffuse stellar radiance associated with scattered sunlight and infrared thermal emission
		- occurs over a broad range of solid angles
- useful to separate out direct stellar beam and diffuse radiance
- stellar flux is
$$
F_{\nu{},*} = I_{\nu{},*}d\Omega{}_{*}
$$
- $d\Omega{}_{*}{}$ is range of solid angles subtended by the stellar beam
- given stellar direct beam is much stronger than diffuse radiance
	- neglect thermal emission or scattering into this direct stellar beam
	- extinction is the total removal of light from direct stellar beam
		- this dominates the change in stellar flux with distance through atmosphere
$$
F_{\nu{},*} = F_{\nu{},*}(0) e^{\int \frac{e_{\nu{}}\rho{}}{\mu{}_{*}}dz'}
$$
- here we use *extinction coefficient* $e_{\nu{}}{}=a_{\nu{}}+s_{\nu{}}$ equal to absorption coefficient plus the scattering coefficient and $\mu{}_{*} = \cos \theta{}_{*}{}$ is zenith angle of the star
	- note the integral is done from higher in atmosphere (eg top) to lower in atmosphere (even surface)
		- this implies the change in $z{}$ is negative and flux decreases
- now we defined the direct stellar beam
	- need to solve Schwarzschild for diffuse component
	- if we ignore scattering there is no diffuse visible-wavelength radiation
		- solve the radiative transfer equation at infrared wavelengths where planetary thermal emission is important

## The two-stream equations

- two-stream equations are an approximate form of radiative transfer equation $dI_{\nu{}}/d\tilde{\tau{}} = B_{\nu{}}-I_{\nu{}}{}$ (Schwarzschild equation in case of no scattering)
	- they track the bulk fluxes rather than studying the details of how the radiance depends on direction
- to begin we make three assumptions
	1. the **plane-parallel** assumption
		- assume radiances and fluxes depend only on height $z{}$ and not on horizontal direction $\theta{},\phi{}{}$
		- typically horizontal scales of atmosphere exceed vertical so $\underline{\nabla}\cdot{}\underline{F}\approx{} \partial{}F/\partial{}z{}$
	2. the **two-stream** approximation
		- assume upward and downward radiances $I_{\nu{}}^{+}{}$ and $I_{\nu{}}^{-}{}$ are individually constant with direction
		- they are not necessarily equal to each other
		- thus we need only keep track of two directions
	3. the **semi-isotropic** assumption
		- need to make some assumptions about directionality of the radiances to calculate $I_{\nu{}}^{+}{}$ and $I_{\nu{}}^{-}{}$
		- assume the distribution of radiances is approximately isotropic
		- allows us to derive approximate angle-averaged forms of the radiative transfer equation in each direction
			- assuming some blackbody behaviour - requires high optical depth
				- not necessarily applicable top of atmosphere
- we remember these can be not equal locally but integrated over all frequencies and all heights must be equal for energy balance
-  first recall we can write upward and downward fluxes as
$$
\begin{align}
F_{\nu{}}^{+}  & = \int_{\Omega{}^{+}} I_{\nu{}}(\underline{\omega{}})\cos \theta{} d\Omega{} \\
F_{\nu{}}^{-}  & = \int_{\Omega{}^{-}} I_{\nu{}}(\underline{\omega{}})\cos \theta{} d\Omega{}
\end{align}
$$
	- here $\underline{\omega{}}{}$ is ray pointing in the direction of the radiance
- we can thus integrate our Schwarzschild equation to see (equation is local so $B_{\nu{}}{}$ treated constant)
$$
\mu{} \frac{dF_{\nu{}}^{+}}{d\tau{}} = \int_{\Omega{}^{+}} I_{\nu{}}(\underline{\omega{}})d\Omega{} - 2\pi{} B_{\nu{}}
$$
	- recall for isotropic radiation $F_{\nu{}}^{+} = F_{\nu{}}^{-}=\pi{}I_{\nu{}} {}$
- now we make *semi-isotropic* assumption by assuming $I_{\nu{}}{}$ is constant in $\Omega{}^{+}{}$ thus $\int_{\Omega{}^{+}}I_{\nu{}}(\underline{\omega{}})d\Omega{} \approx{} 2F_{\nu{}}^{+}{}$
- implying that the mean zenith angle $\bar{\mu{}} = \cos \bar{\theta{}} = \cos 60^{\circ} = 1/2{}$
	- we can write semi-isotropic upward flux as
$$
\frac{1}{2}\frac{dF_{\nu{}}^{+}}{d\tau{}}= \frac{dF^{+}_{\nu{}}}{d\tau{}^{*}} = F_{\nu{}}^{+}-\pi{} B_{\nu{}}{}
$$
	- here we defined $\tau{}^{*}=\tau{}/\cos \theta{} = \tau{}/\bar{\mu{}}{}$
- we can write equivalent equation for semi-isotropic downward flux as
$$
\frac{dF_{\nu{}}^{-}}{d\tau{}^{*}} = - F_{\nu{}}^{-}+ \pi{} B_{\nu{}}
$$
	- the semi-isotropic approximation led to reduced form of radiative transfer equation using appropriate angle-averaging
	- $\bar{\mu{}}=0.5{}$ is not unique, could have equivalent choice $(\cos \theta{})^{2}{}$ and got $\bar{\mu{}}=2/3{}$
	- more generally we take $\tau{}^{*}=(5/3)\tau{}{}$
	- but of course we will continue to use $\bar{\mu{}}=0.5{}$
- ---
- we can recast in terms of net diffuse flux $F_{\nu{}}=F_{\nu{}}^{+}-F_{\nu{}}^{-}{}$
	- and *mean* radiance
$$
\bar{I}_{\nu{}}= \frac{I_{\nu{}}^{+}+I_{\nu{}}^{-}}{2}
$$
- by adding and then subtracting the two direction equations
$$
\begin{align}
-\frac{d}{d\tau{}^{*}} (F_{\nu{}}^{+}-F_{\nu{}}^{-})+(F_{\nu{}}^{+}+F_{\nu{}}^{-}) & = 2\pi{} B_{\nu{}} \\
\frac{d}{d\tau{}^{*}}(F_{\nu{}}^{+}+F_{\nu{}}^{-})-(F_{\nu{}}^{+}-F_{\nu{}}^{-})=0
\end{align}
$$
- if we rearrange and use $F_{\nu{}}^{+}=\pi{} I_{\nu{}}^{+}{}$ and $F_{\nu{}}^{-}=\pi{} I_{\nu{}}^{-}{}$ implying $F_{\nu{}}^{+}+F_{\nu{}}^{-}=2\pi{} \bar{I}_{\nu{}}{}$
$$
\begin{align}
\boxed{-\frac{dF_{\nu{}}}{d\tau{}^{*}}+2\pi{} \bar{I}_{\nu{}}=2\pi{}B_{\nu{}}\\ 2\pi{} \frac{d\bar{I}_{\nu{}}}{d\tau{}^{*}}-F_{\nu{}}=0}


\end{align}
$$

## Solution of the two-zero equations in the case of a semi-grey atmosphere with zero visible opacity

- start with the simplest possible case of a solution of the two stream equations
- this is a 1D atmosphere overlying a surface where the atmosphere is completely transparent to sunlight and absorbs thermal radiation with absorption that is independent of wavelength
	- this atmosphere with absorption in the infrared independent of wavelength is termed **semi-grey**
- let us further assume that the atmosphere and surface are both in radiative equilibrium $\partial{} F/\partial{} z = 0{}$
- this opinion that the net thermal flux $F_{T}{}$ and the net incoming stellar $F_{S}{}$ are in balance
$$
F_{T}- F_{s} =0
$$
- we can now use the two-stream equations to represent the diffuse thermal (infrared) flux
	- we can use definition of $\bar{I}_{\nu{}}{}$ to write
$$
\frac{d}{d\tau{}^{*}}(F^{+}+F^{-})-F_{T} = 0
$$
	- we can integrate to find
$$
F^{+}+F^{-}=F_{T }\tau{}^{*} +\text{constant.}
$$
- the upper boundary condition is $F^{+}(\tau{}^{*}=0)=F_{T}{}$ and $F^{-}(\tau{}^{*}=0)=0{}$
	- this implies that the constant is $F_{T}{}$
$$
\boxed{F^{+}+F^{-}=F_{T}(1+\tau{}^{*})}
$$
- now link to blackbody radiance and thus temperature
- given the net thermal flux is constant in approximation $dF_{T}/d\tau{}^{*}=0{}$ we can write
$$
2\pi{}\bar{I} =  F^{+}+F^{-}=2\pi{}B
$$
- we can now combine equations
$$
\pi{} B = \frac{F^{+}+ F^{-}}{2} = \frac{F_{T}}{2}(1+\tau{}^{*})
$$
- as this is a grey atmosphere $\pi{}B = F_{BB} = \sigma{} T^{4}{}$
	- thus $T=(\pi{}B/\sigma{})^{1/4}{}$
- we can then see
$$
T = \left[ \frac{F_{T}}{2\sigma{}}(1+\tau{}^{*}) \right] ^{1/4}
$$
- we can further combine to see
$$
\begin{align}
F^{+} & =\frac{F_{T}}{2}(2+\tau{}^{*}) \\
F^{-} & = \frac{F_{T}}{2}\tau{}^{*}
\end{align}
$$
- the above  solutions are for the atmosphere
	- now we calculate the fluxes and temperature at the ground
- let us assume the surface is a blackbody that lies at optical depth $\tau{}_{\text{surf}}^{*}{}$ and temperature $T_{g}{}$
- note just above ground we know the atmosphere radiative balance implies $\pi{} B = (F_{T}/2)(1+\tau{}_{\text{surf}}^{*}){}$ and $F^{+}=(F_{T}/2)(2+\tau{}_{\text{surf}}^{*}){}$
	- given flux must be coming from the ground
$$
F_{\text{ground}}^{+}= \frac{F_{T}}{2}(2+\tau{}_{\text{surf}}^{*}) = \pi{} B(T_{g}) = \sigma{} T_{g}^{4}
$$
- solving for the ground temperature we find
$$
T_{g} = \left[ \frac{F_{T}}{2\sigma{}}(2+\tau{}_{\text{surf}}^{*}) \right] ^{1/4}
$$
- we can compare to the air temperature and see that the ground temperature exceeds the air temperature just above the ground
	- there will be a discontinuity between the surface air and ground temperature
![[Pasted image 20261110202333.png|555]]
- note the following results from our solutions above:
	1. $B \propto \tau{}^{*}{}$ while $T \propto(1+\tau{}^{*})^{1/4}{}$
		- at high optical depth the near-surface and ground temperature are much larger than effective temperature $T_{e}=(F_{T}/\sigma{})^{1/4}{}$ - greenhouse effect
	2. note that the atmosphere approaches $T_{e}{}$ at region where $\tau{}^{*}\approx{} 1{}$
		- this agrees with our discussion of the photosphere previously and the resulting fact that we expect emission to space to occur from $\tau{}^{*}\approx{}1{}$ level with an emitted flux of $\sigma{} T_{e}^{4}{}$
	3. the temperature at the top of the atmosphere ($\tau{}^{*}\to{} 0{}$) goes to a constant value of $T = (F_{T}/2\sigma{})^{1/4}{}$
		- this value is equivalent to our previous derivation of the 'skin temperature' using a simple idealised two-layer atmosphere model
- ---
- our solutions are dependent on only $\tau{}^{*}{}$
	- we can try convert to pressure
		- need to make an assumption for how absorption coefficient depends on pressure
	- we know the definition of optical depth (ignoring scaling factor)
		- $d\tau{} = - k \rho{} dz = k \frac{dp}{g}{}$
			- where here $k{}$ is grey absorption coefficient
$$
\frac{d\tau{}^{*}}{dp} = \frac{k}{\bar{\mu{}}g}
$$
- consider case of *constant* absorption coefficient with pressure
	- thus we find
$$
\tau{}^{*} = \frac{k}{\bar{\mu{}}g}p
$$
	- we thus can find
$$
\tau{}^{*} = \tau{}_{\text{surf}}^{*}\left( \frac{p}{p_{\text{surf}}} \right) 
$$
- let us consider *pressure-broadened* case where absorption coefficients linearly increase with pressure
$$
k = k_{0}\frac{p}{p_{\text{surf}}}
$$
- thus when we integrate we find
$$
\tau{}^{*} = \frac{k_{0}}{2\bar{\mu{}}gp_{\text{surf}}}p^{2}
$$
- this can be written as a power-law from surface as
$$
\tau{}^{*} = \tau{}^{*}_{\text{surf}}\left( \frac{p}{p_{\text{surf}}} \right) ^{2}
$$
- we see we can represent as a power law
$$
\tau{}^{*}= \tau{}^{*}_{\text{surf}}\left( \frac{p}{p_{\text{surf}}} \right) ^{\alpha{}}
$$
- substituting this is our expression for *atmospheric temperature* we find
$$
\boxed{T(p)= \left[ \frac{F_{T}}{2\sigma{}}\left( 1+\tau{}^{*}_{\text{surf}}\left( \frac{p}{p_{\text{surf}}} \right)^{\alpha{}}  \right)  \right] }
$$
- here $\alpha{}=1{}$ in case of constant absorption and $\alpha{}=2{}$ in the case of pressure broadening
- ---
- we can consider another case where $\alpha{}=  d \ln p_{gg}/ d\ln p{}$
	- represents ratio of atmospheric to greenhouse gas scale height
	- here $p_{gg}{}$ is the partial pressure of some (condensible) greenhouse gas like water
	- decreases in mixing ratio with height such that
$$
p_{gg} = p_{gg,0}\left( \frac{p}{p_{0}} \right) ^{\alpha{}}
$$
	- this implies if absorption coefficient of greenhouse gas is constant and no other greenhouse gases then
$$
\tau{}^{*} = \tau{}^{*}_{\text{surf}}\left( \frac{p}{p_{\text{surf}}} \right)^{\alpha{}}
$$
	- for water vapour $\alpha{} = 4{}$
![[Pasted image 20261111093557.png]]
- we see value of $\alpha{}{}$ changes slope of deep atmospheric thermal profile
	- higher $\alpha{}{}$ leading to steeper T-P profiles at depth
	- all profiles tend to same skin temperature
		- governed only by $F_{T}{}$
	- we showed dry adiabat for comparison
		- thus for $\alpha{}=2{}$ and $\alpha{}=4{}$ are unstable to convection
	- in general the profile near the surface is unstable in the optically thick limit if $4R/\alpha{} c_{p}<1{}$
		- this is satisfied for $\gtrsim2{}$
		- this implies deep troposphere on earth and other planets with pressure broadening and/or greenhouse gases that decay with height
	- this implies in general our cases of high $\alpha{}{}$ unstable to convection implies purely radiative breaks down in these regimes
	- I must solve for **radiative-convection equilibrium** (RCE)
		- including both the deep adiabat as deep tropospheric structure
		- effects of the radiating temperature requiring numerical solutions for accuracy


# Related