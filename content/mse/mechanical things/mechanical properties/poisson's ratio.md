#mse 

poisson's ratio:
- constant that describes the ratio between normal strain in one direction and compressive strain in the other
- $\nu=-\dfrac{\epsilon_{\text{transverse}}}{\epsilon_{axial}}$

negative sign so ratio is positive, because most materials thin as they are stretched
there are some foams with negative

upper limit of $\nu=0.5$:
- assuming no volume change at all = perfectly incompressible

examples:

| poisson's ratio | material                    | explanation                                                                                                                                                                  | interpretation of value                           |
| --------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| 0.5             | rubber, clay, gels          | when pulled, covalent bonds not broken, polymer chains untangle with weak intermolecular forces<br><br>when compressed, polymer chains cannot pack closer, so bulge sideways | much easier to change shape than to change volume |
| 0.4 ish         | soft metals $\ce{Au,Pt,Pb}$ | large, polarisable electron clouds slip past each other. easier to shear and slide laterally                                                                                 |                                                   |
| 0.3 ish         | hard metals ( TMs)          | electron sea slightly directional with $d$-orbitals                                                                                                                          |                                                   |
| 0.3 ish         | rigid plastics              | cross links, steric hindrance, bending carbon backbone angles (below glass transition temperature at room temperature) to open up space                                      |                                                   |
| 0.12            | $\ce{Be}$                   | directional sea of delocalised electron, $2s$-orbitals mixing with highly directional, empty $2p$-orbital                                                                    |                                                   |
| 0.1 ish         | diamond, glass              | difficult to bend directional covalent bonds $sp^{3}$, so stretch instead                                                                                                    |                                                   |
| 0 ish           | cork, sponge                | air pockets expand or contract, no bond breaking                                                                                                                             | much easier to change volume than to change shape |
| negative 😵‍💫  | special foams, other stuff  | rotating tetrahedra                                                                                                                                                          |                                                   |

applications of auxetic materials:
- coronary heart disease stents:
	- compressed compactly to insert, expand radially when at right place
- helmet:
	- when struck (compressed), an auxetic pad draws material _inward_ toward the point of impact, making it denser and better at absorbing energy rather than squishing away from the hit


auxetic materials:
- bow-tie honeycomb
![[auxetic 1.png]]


- rotating squares
![[auxetic 2.png]]


- rotating triangles






derivation of upper limit:
- assume isotropic material (bond spacing, stiffness same in all directions)
- deform in axial direction ($z$) by $\epsilon$
initial volume:
$$
V_{0}=L_{x}L_{y}L_{z}
$$
then, by assumption of isotropy
$$
\epsilon_{x}=\epsilon _{y}=-\nu\epsilon
$$
so
$$
\begin{gather}
L_{x}'=L_{x}(1-\nu\epsilon)\\
L_{y}'=L_{y}(1-\nu\epsilon)\\
L_{z}'=L_{z}(1+\epsilon)
\end{gather}
$$
and
$$
\begin{align}
V'&=L_{x}'L_{y}'L_{z}' \\
 & =V_{0} (1-\nu\epsilon)^{2}(1+\epsilon) \\
 & = V_{0}(1-2\nu\epsilon+\nu^{2}\epsilon^{2})(1+\epsilon) \\
 & = V_{0}(1+\epsilon-2\nu\epsilon-2\nu\epsilon^{2}+\nu^{2}e^{2}+\nu^{2}\epsilon^{3}) \\
\end{align}
$$
assuming small strains
$$
\begin{align}
V' & = V_{0}(1+\epsilon-2\nu\epsilon) \\
\frac{V'}{V_{0}}  & =1+\epsilon-2\nu\epsilon\\
\end{align}
$$
$$
\frac{\Delta V}{V_{0}}=\frac{V'-V_{0}}{V_{0}}=\frac{V'}{V_{0}}-1=\epsilon(1-2\nu)
$$

$\Delta V\ge 0$ because shrinking under tension means the material releases energy instead of absorbing energy
- imagine interatomic potential curve such as Lennard-Jones
- pulling increases $r$ past $r_{0}$
- on average, bond distance will increase
- however, if material were to shrink, average bond distance must be less than $r_{0}$
- this suggests that there is not actually an energy minimum at $r_{0}$
- however, this is contradicted by the material being stable
	- metastability possible... but in the valley should be $\nu\le{0}.5$

then
$$
\epsilon(1-2\nu)\ge{0}\implies\nu\le{0}.5
$$

