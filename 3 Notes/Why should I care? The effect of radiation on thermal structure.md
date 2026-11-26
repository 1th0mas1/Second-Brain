---
old: false
Tags:
  - w-ing
Index: 11.1
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 2
---
up: [[Atmospheres and Oceans.base]]

# Why should I care? The effect of radiation on thermal structure

- so far only considered effect of atmosphere on radiation field
	- radiation also affects the atmosphere by causing heating and/or cooling
- consider slab of atmosphere
![[Pasted image 20261110150752.png]]
- we have thickness $\Delta{} z{}$
	- impinging radiative flux $F(z){}$ coming into the bottom
	- flux $F(z+\Delta{}z){}$ emerging from the tpp
- the difference in flux will cause heating/cooling as
$$
-[F(z+\Delta{}z)-F(z)] = q\rho{}\Delta{}z
$$


- here $q{}$ is the thermodynamic heating/cooling per mass and $\rho{}q{}$ is the heating/cooling per volume
	- thus the columnar heating is
$$
q\rho{} = - \frac{F(z+\Delta{}z)-F(z)}{\Delta{}z} = -\frac{ \partial F }{ \partial z }
$$
	- usually dominant gradient of flux is vertical
		- however for 3D radiation more generally
$$
\rho{}q = -\underline{\nabla}\cdot{}\underline{F}
$$

## Radiative equilibrium

- specific state of **radiative equilibrium** occurs when
$$
\underline{\nabla}\cdot{}\underline{F} = 0
$$


	- this implies there is no net radiative flux and thus no heating/cooling
	- typically atmospheres are *not* in a state of *local* radiative equilibrium
		- even though they are generally close to overall energy balance
	- they aren't in local equilibrium because atmospheric motions occur driven by radiative equilibrium state
		- it is still a useful zeroth-order model of atmosphere
			- especially treatments that don't include dynamics
- radiative equilibrium is the state to which atmosphere is constantly being forced by the atmosphere, while dynamics acts to take it away from this state
# Related