#chem 
LAMMPS — molecular dynamics

algorithm:
1. define particle starting positions and velocities (random if gas, structured otherwise)
2. update positions with $v\Delta t$
3. measure forces b/w particles
4. update $v\to v+\frac{\sum f}{m}\Delta t$
5. go to step 2, repeat

timestep: 1 femtosecond $10^{-15}\ \pu{ s}$

model:
- lennard-jones potential on centre of oxygen
	- to capture nuclear repulsion and dispersive behaviour
- partial positive charge on H & partial negative charge on O, off centre
	- to capture polar behaviours
- rigid bonds and angles
- H-bonding not explicitly designed
	- still turns out to simulate quite well

limitations:
- nano-scale analysis only
- ~10 minutes for $6\times{1}0^{11}$ calculations
- largest source of error is in scale of timestep
- does not capture:
	- vibrations & bends
	- auto-ionisation
	- quantum effects (nuclear and electron)

but, suitable for melting study
$$
\ce{H_{2}O(s)<=> H_{2}O(l);\quad\Delta G=0}
$$at temperature $T$ is melting point

$T_{m}^{\text{predicted}}=272.6\ \pu{ K}$
$T_{m}^{\text{expected}}=273.15\ \pu{ K}$
