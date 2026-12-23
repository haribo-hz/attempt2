#mse 

engineering:
- divided by original area
true:
- divided by instantaneous area

$$
\sigma_{\text{eng}}=\frac{F}{A_{0}}
$$
$$
\sigma_{\text{true}}=\frac{F}{A_{i}}
$$

$$
\begin{align}
F&=\sigma_{\text{eng}}A_{0} \\
\sigma_{\text{true}}&=\frac{\sigma_{\text{eng}}A_{0}}{A_{i}}
\end{align}
$$
assumption:
$$
V_{0}=Vi\implies A_{0}L_{0}=A_{i}L_{i}
$$
$$
\begin{align}
\sigma_{\text{true}}&=\sigma_{\text{true}} \frac{L_{i}}{L_{0}} \\
&=\sigma_{\text{true}}(\epsilon_\text{eng}+1)
\end{align}
$$


$$
\begin{align} \\
\mathrm{d}\epsilon_{\text{true}}&=\frac{\mathrm{d}l}{l}\\
\epsilon_{\text{true}}&=\int_{L_{0}}^{L_{i}} \frac{\mathrm{d}l}{l}\\
\epsilon_{\text{true}}&=\ln\left(\frac{L_{i}}{L_{0}}\right)
\end{align}
$$

assumes uniform deformation and constant volume

$$
\begin{align}
\epsilon_{\text{eng}}&=\frac{\Delta L}{L_{0}}\\ \\
&=\frac{L_{i}-L_{0}}{L_{0}} \\
&=\frac{L_{i}}{L_{0}}-1 \\
\epsilon_{\text{eng}}+1&=\frac{L_{i}}{L_{0}} \\
\therefore\epsilon_{\text{true}}&=\ln\left(\epsilon_{\text{eng}}+1\right)
\end{align}
$$
