\subsection*{1}

The lateral thrust exerted by water on the side of the dam is a triangular load with maximum value $h \cdot \gamma_e \cdot g = h \cdot 1000 \cdot 10 = 10 \cdot h \; kN/m^2$. 

Additionally, we admit that there is also an upward thrust created by water that infiltrated in the soil underneath the dam. This load is also triangular and its maximum value is also $10 \cdot h \; kN/m^2$

We assume performing the calculation on 1 m long representative segment of the dam.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Questions/H_Barrage de…_Questions_Fig.1.pdf}}
\end{figure}

These loads can be reduced to equivalent concentrated loads that can be used to calculate the moment around B as depicted below.

\subsection*{2}

The volume of concrete for a $1 \; m$ deep slice of dam is $v_c = \frac{b \cdot h}{2}$

Then, the weight of the dam is $v_c \cdot \gamma_c \cdot g = \frac{b \cdot h}{2} \cdot 2500 \cdot 10 = 12.5 \cdot b \cdot h \; kN/m$

The centre of mass of the dam is that of a triangle, that is $\frac{2}{3} \cdot b$ away from $B$.

\subsection*{3}

Once all the external loads are simplified into concentrated loads and drawn on the cross section of the dam, we can simply calculate the moment around $B$.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Questions/H_Barrage de…_Questions_Fig.2.pdf}}
\end{figure}

\[M_B = - 5 \cdot h^2 \cdot \frac{h}{3} - 5\cdot h \cdot b \cdot \frac{2\cdot b}{3} + 12.5 \cdot h \cdot b \cdot \frac{2\cdot b}{3}\]

The dam does not uplift if and only if $M_B \geq 0$. We find $h \leq \sqrt{3} \cdot b$
