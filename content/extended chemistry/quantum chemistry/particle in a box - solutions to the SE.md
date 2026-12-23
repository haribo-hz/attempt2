#chem

application:
- $\pi$ bond

assumptions:
- free particle
- no external forces/fields: $\hat{V}(\Psi)=0$
- confined on a 1D axis with length $L$

intuition:
- particle can be anywhere, with equal probability everywhere
- particle can have any energy (velocity)
- particle has constant energy everywhere

$$
\begin{align}
H&=\hat{T}+\hat{V} \\
&=\hat{T}=-\frac{\hbar^{2}}{2m}\frac{\mathrm{d^{2}}}{\mathrm{d}x^{2}}\quad(\text{assumptions}) \\
\end{align}
$$

requirements:
- $\Psi$ must be 0 at $x<0,x>L$
- $\Psi$ must be continuous (derivative must not be infinite, meaning infinite energy)
- $\Psi$ must be symmetrical because the problem (box) is symmetrical

general solution:
$$
\begin{align}
\Psi(x)&=N\sin Ax \\
\implies \frac{\mathrm{d^{2}\Psi(x)}}{\mathrm{d}x^{2}}&=-NA^{2}\sin Ax
\end{align}
$$
substitute into SE
$$
\vdots
$$
$$
\sin Ax\left( \frac{\hbar^{2}A^{2}}{2m}-E \right)=0
$$
thus, if sine term is non-zero:
$$
E=\frac{\hbar^{2}A^{2}}{2m}
$$
which is not a function of $x$ nice

however, must fit boundary conditions: $|\Psi|^{2}=0$ at $x<0,x>L$

solve for $A$ using boundary conditions

$$
\begin{align}
\Psi&=\sin Ax \\
AL&=0 \\
\implies A&=\frac{n\pi}{L},n=1,2,3,\dots
\end{align}
$$
($n\not=0$ because then $\sin Ax=0\ \forall x$)

therefore

$$
E_{n}=\frac{h^{2}n^{2}}{4mL^{2}}
$$
$$
n\not=0\implies E_{n}\not=0
$$
so the particle must always have velocity (non-zero)

for $n=1$, most probable position is in middle of box

as $n$ gets bigger, more and more equal peaks, so quantum does fit classical intuition as energy approaches higher values

conclusion: as $L$ gets smaller, box gets more constrained, $E_{n}$ gets larger

$L\to\infty,E_{n}\to{0}$


$$
\begin{gather}
-\frac{\hbar^{2}}{2m}\Psi(x)+\cancel{ V(\Psi(x)) }=E\Psi(x) & \text{since v=0} \\
\frac{d^{2}}{dx^{2}}\Psi(x)=-\frac{2mE}{\hbar^{2}}\Psi(x)\\
\end{gather}
$$

$$
\begin{gather}
\lambda=\frac{h}{mc}&E=\frac{1}{2}mc^{2}&\hbar=\frac{h}{2\pi}&m=\frac{\lambda c}{h}
\end{gather}
$$
energy is kinetic only


$$
\begin{gather}
-\frac{2mE}{\hbar^{2}}=-\frac{2\left( \frac{\cancel{ h }}{\lambda \cancel{ c }} \right)\left( \frac{\lambda c}{\lambda} \right)}{\left( \frac{h}{2\pi} \right)^{2}}
\end{gather}
$$

particle in a box:
- increase length of box: lower energy
