---
old: false
Tags:
  - w-ing
Index: 8.5
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 1
---
up: [[Atmospheres and Oceans.base]]

# Probing the thermal structure

- directly probe temperature-pressure profile by measuring spectral features in emission spectra of planets
![[Pasted image 20261109111821.png|619]]
- temperature-pressure profile is coupled to spectral features
- we observe the *eclipse depth* $F_{p}/F_{*}$ - planet flux normalised to stellar flux
	- measured in secondary eclipse (planet passing behind star)
	- continuum rises with wavelength as planet is much cooler than star
		- ratio of two blackbodies $B_{\nu{}}(T_{p})/B_{\nu{}}(T_{*})$ increases towards longer wavelengths
- at each wavelength we see emission from roughly where $\tau{}\approx{}1$ ([[Optical path and optical depth]])
	- continuum (where absorber doesn't absorb) comes from deeper continuum photosphere
	- at $\lambda_{\text{abs}}$ an absorber higher up has large $k_{\nu{}}$ so $\tau{}=1$ is reached higher up
		- it absorbs radiation from below and re-emits at *its own* temperature $B_{\nu{}}(T)$ at that level
	- so feature tells us temperature of absorber's level relative to continuum level
- non inverted atmospheres where temperature decreases with decreasing pressure (ie with height)
	- spectral features appear as dips in the emission spectrum at wavelengths where opacity from absorbers is large
		- absorber re-emits at cooler temperature than hotter, deeper continuum
- inverted atmospheres (temperature increases with height)
	- features appear as *bumps* - absorber re-emits at hotter temperature than continuum
	- inversion needs stronger absorption of starlight than of IR higher up ($k_{\text{vis}}>k_{\text{IR}}$) - 'anti-greenhouse'
		- tropospheres have $k_{\text{vis}}<k_{\text{IR}}$ so $p_{\text{IR}}<p_{\text{vis}}$ - greenhouse, non inverted
- isothermal atmospheres show *no feature*
	- absorber re-emits at same temperature as continuum
	- molecule present but undetectable in emission
- features are smooth not top hats due to line broadening (eg pressure broadening)
	- opacity peaks at line centre and falls off into the wings
	- line centre reaches $\tau{}=1$ highest up (lowest $p$) so probes temperature furthest from continuum - deepest dip / biggest bump
	- wings form deeper, closer to continuum level - feature fades into continuum
- size of a feature set by temperature contrast between absorber's $\tau{}=1$ level and continuum photosphere
	- absorber higher up (lower $p$) probes a temperature further from continuum - bigger dip or bump
	- why molecule 2 (higher) has larger features than molecule 1 (deeper)
- molecule 2's dip need not sit *below* molecule 1's even though molecule 2 is colder
	- because $F_{p}/F_{*}$ rises with wavelength and $\lambda_{2}>\lambda_{1}$
	- plotting $F_{p}$ (or brightness temperature) instead, molecule 2's feature would be colder/lower

# Related

- [[Optical path and optical depth]]
- [[Schwarzschild's equation]]