---
old: false
Tags:
  - w-ing
Index: 14.1
Class:
  - Atmospheres and Oceans
Topics:
  - Radiative transfer 3
  - Spectral line formation
---
up: [[Atmospheres and Oceans.base]]

# Atomic and molecular transitions

- three main types of transitions in planetary atmospheres leading to absorption or emission
	- rotational
	- vibrational
	- electronic
- consider emission of a photon as due to discrete/quantized transition
	- from upper to lower energy state (for emission)
	- from lower to upper energy state (for absorption)
![[Pasted image 20261122102549.png|377]]
- quantised nature of transition implies specific wavelengths can be absorbed/emitted
- electronic transitions are change in energy states of an electron
	- occur for monatomic species as well as molecules
	- change in energy levels $\Delta{}E = h\nu{}{}$
- vibrational and rotational modes only occur for molecules
	- due to the relative motions of atoms with respect to each other (for vibrational)
	- due to rotation of the molecule about a given axis (for rotational)
![[Pasted image 20261122103945.png|331]]
- ---
- a simple model for vibrational energy levels is harmonic oscillator
$$
E_{p}(x) = \frac{K}{2}(x-x_{0})^{2}
$$
- here $x{}$ is the separation of the atoms, $x_{0}{}$ is the equilibrium separation, and $K{}$ is a constant
	- quantum mechanics shows allowed energy levels given by
$$
E_{\mathcal{V}} = h\nu{}_{0}\left( \mathcal{V}+\frac{1}{2} \right) 
$$
- where $\mathcal{V}{}$ is vibrational quantum number ($\mathcal{V} = 0,1,2,\dots{}$)
- dipolar transitions have $\Delta{} \mathcal{V}=\pm 1{}$
	- corresponding to energy change $\Delta{} E_{\mathcal{ V}} = \pm h \nu{}_{0}{}$
- typically vibrational lines occur in infrared wavelength ($\sim 1 - 20\text{ }\mu{}\text{m}{}$)
- ---
- rotational energy levels quantised in atomic angular momentum $L{}$
	- varies with rotational quantum number $J{}$ for a diatomic molecule
$$
L^{2} = J(J+1)\hbar{}^{2}
$$
- corresponding allowed rotational energy levels for a diatomic molecule are
$$
E_{J} = \frac{L^{2}}{2} = \frac{J(J+1)\hbar{}^{2}}{2I}
$$
- where $I{}$ is the moment of inertia of the molecule
- expression valid for linear rotators (only have two non-zero moments of inertia) and spherical top molecules (all three moments of inertia equal)
- thus change in energy for rotational transition given by
$$
\Delta{} E_{J} = \frac{\hbar{}^{2}}{I}(J+1)
$$
- for rotational lines, strength depends on population of lower state
	- given by boltzmann distribution
$$
N_{J}=  N_{0}g_{J}e^{-\frac{E_{J}}{k_{B}T}}
$$
- $g_{J} {}$ is degeneracy of $J{}$th level
	- for linear rotators we get
$$
N_{J} = (2J+1)N_{0}e^{-\frac{J(J+1)\hbar{}^{2}}{2Ik_{B}T}}
$$
- these have much smaller spacing than vibrational
	- typically occur in far infrared or microwave ($100-10^{4}\text{ }\mu{}\text{m}{}$)
- ---
- molecules can have coupled rotational and vibrational states
	- energy of rotational transitions typically lower than vibrational transitions
		- if vibrational transitions are excited then rotational transitions are also excited
	- molecules aren't rigid so rotational states can couple to vibrational through coriolis and centrifugal forces
		- 'ro-vibrational' transitions
- molecular dipole moments typically needed for significant optically active transitions
	- 'one can think of infrared light as providing a large-scale fluctuating electric field and magnetic field which alters the environment in which the molecule finds itself'
		- strongest and most active transitions correspond to interactions between EM field and a molecule of net charge
		- linear molecules with no net dipole moment don't have observable spectra in isolation
		- while molecules with dipole moments can have strong transitions
	- rule of thumb:
		- electronic energy level requires $\sim 10\text{ eV}{}$ to excite
		- vibrational energy levels require $\sim 0.1\text{ eV}{}$ to excite
		- rotational levels require $\sim 0.01\text{ eV}{}$ to excite
- one more transition that leads to temporary dipole moment is due to collisions

# Related