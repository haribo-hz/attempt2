#chem


classical mechanics:
$$
F(x,t)=m\ddot{x}\rightsquigarrow \vec{x}(t)
$$

$\Psi(x,t)$ replaces $\vec{x}(t)$

found by solving time-dependent Schrödinger equation
$$
i\hbar \frac{\partial\Psi}{\partial t}=-\frac{\hbar^{2}}{2m}\frac{\partial^{2}\Psi}{\partial x^{2}}+V\Psi
$$



born's statistical interpretation:
$$
\left| \Psi(x,t) \right|^{2}
$$
represents probability density function for $X(t)$, the result of a measurement of position at time $t$

$$
P(a\le x\le b;t)=\int^{b}_{a}\left| \Psi(x,t) \right|^{2}\,\mathrm{d}x
$$

suppose a continuous $|\Psi|^{2}$, and a position measurement results in position $C$. Question: where was the particle immediately before the measurement?
1. realist position: particle was at $C$
	- implies that QM is incomplete
2. orthodox position: the particle wasn't really anywhere
	- the act of measurement forces the particle to a single position
	- measurement causes things to happen
3. agnostic position: "shut up and calculate"
- just use the physics to make predictions
- question is non-sensical… how can we measure something before we measure it







Schrödinger Equation
$$
\begin{equation}
\underset{\begin{array}{}
\text{Hamiltonian} \\
\text{operator}
\end{array}}{ \hat{H} }\Psi=\underset{\begin{array}{}
\text{energy} \\
\text{(kinetic + potential)}
\end{array}}{ E }\Psi
\end{equation}
$$

$$
\hat{H}=\hat{T}+\hat{V}
$$

the hamiltonian operator can be thought of as a set of mathematical transformations to the wave function
- postulate of quantum mechanics
- comes from the emission spectrum of $\ce{^1H}$

solving the Schrödinger Equation gives solutions which are the atomic orbitals
- note the wave function can contain imaginary numbers

$$
\Psi\longrightarrow\Psi(r,\theta,\phi)=\underset{\text{radial coordinate / radius}}{ R(r) }\cdot Y(\underset{\text{polar angle}}{ \theta }, \underset{\text{azimuthal angle}}{ \phi })
$$

$$
\begin{gather}
-\frac{\hbar}{2m}\nabla^{2}\Psi+v \Psi = E\Psi\\
\nabla^{2}=\frac{\partial^{2}}{\partial x^{2}}+\frac{\partial^{2}}{\partial y^{2}}+\frac{\partial^{2}}{\partial z^{2}}\\ \\
\Psi=\Psi(x,y,z) \\ \\
\text{considering only in the x-dimension}\\
-\frac{\hbar}{2m}\frac{d^{2}}{dx^{2}}\Psi+v \Psi = E\Psi\\
E_{k}=\frac{mv_{x}^{\ 2}}{2}\equiv \frac{m^{2}v_x^{\ 2}}{2m}\equiv \frac{p_{x}^{\ 2}}{2m}\\
\hat{p_{x}}=\frac{\hbar}{i}\frac{d}{dx}\\
\hat{p_{x}}^{2}=-\hbar^{2}\frac{d^{2}}{dx^{2}} \\
-\hbar^{2}\frac{d^{2}}{dx^{2}}+v=E \\
\left( -\hbar^{2}\frac{d^{2}}{dx^{2}}+v \right)\Psi(x)=E\Psi(x) \\
\hat{H}\Psi(x)=E\Psi(x)
\end{gather}
$$

to "derive" in 3 dimensions, replace partial x with Laplacian operator (three variable function)

in quantum mechanics, physical quantities (i.e. momentum) can be replaced by quantum mechanical operators (like a composition, but can contain derivatives)

formal rigorous derivation is not possible

solving the Schrödinger Equation gives solutions which are the atomic orbitals
- note the wave function can contain imaginary numbers

$$
\Psi\longrightarrow\Psi(r,\theta,\phi)=\underset{\text{radial coordinate / radius}}{ R(r) }\cdot Y(\underset{\text{polar angle}}{ \theta }, \underset{\text{azimuthal angle}}{ \phi })
$$

the radial coordinate and angular component generates quantum numbers