---
old: false
Tags:
  - w-ing
Index: 13.1
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 2
---
up: [[Atmospheres and Oceans.base]]

# A band semi-grey atmosphere model

- real atmospheres not grey or double-grey
	- have absorption centred on bands
	- absorption coefficients of real planetary atmosphere is strongly dependent on frequency
		- frequency dependence of absorption coefficients further depends on temperature, pressure atmosphere composition
- start by considering idealised band
	- top hat model
$$
k_{\nu{}} = \begin{cases}
k_{b} & \text{for }\nu{}_{1}< \nu{}< \nu{}_{2} \\
0 & \text{otherwise} 
\end{cases}
$$
![[Pasted image 20261121163153.png|360]]
- flux spectrum of planetary atmosphere absorbing as this idealised band model would look like a cooler blackbody inside absorption band
	- a second hotter blackbody outside the absorption band
- integrate two-stream equations of radiative transfer over band
$$
\begin{align}
-\frac{dF_{b}}{d\tau{}_{b}^{*}}+2\pi{} \bar{I}_{b}  & = 2 \sigma{} T^{4}\beta{} \\
2\pi{} \frac{d \bar{I}_{b}}{d\tau{}^{*}_{b}} & = F_{b} 
\end{align}
$$
- here $F_{b}{}$ is net flux integrated over the band
	- $\bar{I}_{b}{}$ is mean radiance integrated over band
	- $\tau{}_{b}^{*}{}$ is the scaled optical depth in the band
	- $\beta{}{}$ is equivalent bandwidth defined as
$$
\beta{} = \int_{\nu{}_{1}}^{\nu{}_{2}} \frac{\pi{}B_{\nu{}}}{\sigma{}T^{4}}d\nu{}
$$
- we can recover semi-grey model we previously had by taking $\beta{} = 1{}$
- conversely $\beta{} = 0{}$ is the limit of infinitely narrow band
- for CO2 band we can do $\beta{}{}$ as a function of $T{}$
![[Pasted image 20261121164033.png|393]]
- boundary conditions similar to semi-grey case
- no downward diffuse IR flux at top of atmosphere ($F_{b}^{-}(\tau{}_{b}^{*}=0)=0{}$)
	- and ground at surface temperature $T_{\text{surf}}{}$ radiates as blackbody, $\beta{}{}$ of which occurs in band ($F_{b}^{+}=\beta{} \sigma{}T_{\text{surf}}^{4}(\tau{}^{*}_{b,\text{surf}}){}$)
- boundary conditions can be written using band net flux $F_{b}{}$
$$
\begin{align}
2\pi{} \bar{I}_{b}(\tau{}_{b}^{*} = 0)  & = F_{b}(\tau{}_{b}^{*}=0)\\ 

2\pi{} \bar{I}(\tau{}_{b,\text{surf}}^{*})+F_{b}(\tau{}_{b,\text{surf}}^{*})  & = 2\beta{} \sigma{}T^{4}


\end{align}
$$
- top of atmosphere's radiative equilibrium implies upward infrared equals downward stellar flux
$$
\boxed{F_{b}+(1-\beta{})\sigma{} T_{\text{surf}}^{4} = F_{S}}
$$
- LHS has both atmospheric contribution from within band as well as upward IR flux from surface
	- because $F_{S}{}$ and $\beta{}{}$ are constant, then $F_{b}{}$ is also constant with altitude
- thus we can rewrite equation
$$
\boxed{2\pi{} \bar{ I}_{b} = 2\beta{} \sigma{} T^{4}}
$$
- we can integrate $2\pi{}(d\bar{I}_{b}/d\tau{}_{b}^{*}) = F_{b}{}$ from $\tau{}_{b}^{*}{}$ to top of atmosphere
$$
\boxed{2\pi{}\bar{I}_{b}(\tau{}_{b}^{*}) = F_{b}(1+\tau{}_{b}^{*})}
$$
- we can then integrate from $\tau{}_{b}^{*}{}$ to bottom of atmosphere $\tau{}_{b,\text{surf}}^{*}{}$ and apply boundary conditions
$$
\boxed{2\pi{} \bar{I}_{b}(\tau{}_{b}^{*}) = 2\beta{} \sigma{} T_{\text{surf}}^{4} - F_{b}(1-\tau{}_{b}^{*}+\tau{}_{b,\text{surf}}^{*})}
$$
- we can use four boxed equations to find
$$
\begin{align}
\sigma{}T_{\text{surf}}^{4}  &  = F_{S}\left[ \frac{2+\tau{}_{b,\text{surf}}^{*}}{2+(1-\beta{})\tau{}_{b,\text{surf}}^{*}} \right]  \\
\sigma{}T^{4} &  = F_{S} \left[ \frac{1+\tau{}_{b}^{*}}{2+(1-\beta{})\tau{}_{b,\text{surf}}^{*}} \right] 
\end{align}
$$
- as before in semi-grey with no visible opacity, there is a temperature discontinuity between surface and overlying atmosphere
- replace optical depth with Planck weighted optical depth $\tau{}^{*} = \beta{} \tau{}_{b}^{*}{}$
$$
\begin{align}
\sigma{}T_{\text{surf}}^{4} & = F_{S}\left[ \frac{2\beta{} +\tau{}_{\text{surf}}^{*}}{2\beta{} +(1-\beta{})\tau{}_{\text{surf}}^{*}} \right]  \\
\sigma{}T^{4}  & = F_{S}\left[  \frac{\beta{}+\tau{}^{*}}{2\beta{}+(1-\beta{})\tau{}_{\text{surf}}^{*}} \right] 
\end{align}
$$
![[Pasted image 20261121173414.png|407]]
- note surface temperature in this non-grey case at $\tau{}_{\text{surf}}^{*}\to{} \infty{}$ is $\sigma{}T_{\text{surf}}^{4} = F_{S}/(1-\beta{}){}$ which is finite and independent of $\tau{}_{\text{surf}}^{*}{}$
	- this is different from pure semi-grey case
		- sound surface temperature would tend to infinity
	- in optically thick limit the photon in absorption band do not contribute to outgoing IR flux
	- only emission in window region contribute to top of atmosphere energy balance
		- surface temperature only depends on spectral width at high optical depth
	- quite different from grey case where $\beta{} = 1{}$ where skin temperature is $T_{\text{skin}}= T_{e}/2^{1/4}{}$
- in a grey case the stratospheric temperature goes to zero as $\tau{}_{\text{surf}}^{*}\to{} \infty{}$
	- surface temperature remains finite in band-grey case
		- reducing upward flux in absorption band, yet absorption band is only band where stratosphere can absorb
			- makes stratosphere cooler for increasing $\tau{}_{\text{surf}}^{*}{}$




# Related