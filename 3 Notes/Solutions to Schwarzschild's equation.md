---
old: false
Tags:
  - w-ing
Index: 9.2
Class:
  - Atmospheres and Oceans
Topics:
---
up: [[Atmospheres and Oceans.base]]

# Solutions to Schwarzschild's equation

## Pure absorption: Beer's law

- if medium is purely absorbing then $B_{\nu{}}=0{}$ then we can simply integrate to find
$$
\boxed{\text{Beer's law: }I_{\nu{}} =I_{\nu{}}(0)e^{-\tilde{\tau{}}}}
$$
- for pure absorption the optical path $\tilde{\tau{}}{}$ can be interpreted as e-folding scale of radiance
	- if $\tilde{\tau{}}\gg1{}$ then the region is optically thick and $I_{\nu{}}\approx{}0{}$
	- if $\tilde{\tau{}}{}\ll 1$ then the region is optically thin and $I_{\nu{}}\approx{} I_{\nu{}}(0){}$
- Beer’s law has wide range of applications
	- propagation of sunlight through Earth's atmosphere
		- thermal radiance of earth is quite small in the optical

## Isothermal atmosphere

- consider isothermal medium
	- $B_{\nu{}}{}$ is constant (as it would be temperature dependent)
	- change variables in Schwarzschild equation
$$
\begin{align}
\chi{} & = I_{\nu{}} - B_{\nu{}}  \\
d\chi{} &  = dI_{\nu{}} 
\end{align}
$$
- thus we can rewrite schwarzschild's equation
$$
\frac{d\chi{}}{d\tilde{\tau{}}} = -\chi{}\to{} \chi{} = \chi{}_{0}e^{-\tilde{\tau{}}}
$$
- plugging back in we find
$$
\boxed{I_{\nu{}} = B_{\nu{}}+(I_{\nu{}}(0)-B_{\nu{}})e^{-\tilde{\tau{}}}}
$$
- again we can consider some limits of this
	- small optical path $\tilde{\tau{}}\ll 1{}$ radiance is same as when entered slab $I_{\nu{}}\approx{} I_{\nu{}}(0){}$
	- large optical path $\tilde{\tau{}}\gg1{}$ radiance approaches that of infinitely opaque isothermal medium acting as blackbody $I_{\nu{}}\approx{}B_{\nu{}}{}$
		- if $I_{\nu{}}(0)=0{}$ then e-folds towards blackbody $I_{\nu{}} = B_{\nu{}}(1-e^{-\tilde{\tau{}}}){}$

## General solution

- we can use an integrating factor of $e^{\tilde{\tau{}}}{}$
$$
\frac{d}{d\tilde{\tau{}}}(e^{\tilde{\tau{}}}I_{\nu{}}) = e^{\tilde{\tau{}}}B_{\nu{}}
$$
- thus we can integrate to find
$$
\boxed{I_{\nu{}}(\tau{}) = I_{\nu{}}(0)e^{-\tilde{\tau{}}}+\int_{0}^{\tilde{\tau{}}}e^{\tilde{\tau{}}'-\tilde{\tau{}}}B_{\nu{}}d\tilde{\tau{}}'}
$$



# Related

- [[Schwarzschild's equation]]