\subsection*{1}

The forces applied as follows. We can sum up the hydraulic pressure on either side to simplify the calculations. Once this is done, the forces are reduced to concentrated loads and the reactions can be computed using equilibrium.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/T_Dimensionnement d’une…_Solutions_Fig.1.jpg}}
\end{figure}

Now using the differential equations for equilibrium, we know that:

\begin{itemize}
    \item The N diagram will be triangular as the self-weight of the wall is uniformly distributed
    \item The V diagram will be triangular when the hydraulic pressure is constant and will follow a parabola when the pressure is triangular
    \item The M diagram will be a second order parabola when the shear force is triangular and a third order parabola when the shear force follows a second order parabola
\end{itemize}

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/T_Dimensionnement d’une…_Solutions_Fig.2.jpg}}
\end{figure}

\subsection*{2}

To determine the defining load case, it is always a good idea to trace the line of influence. To draw the line of influence of the maximum moment, we introduce a rotation at the base of the wall. We instantly see that the defining load case is when one of the reservoirs is full and the other empty. We choose to fill reservoir 1 so we have $h_1 = 4 \;m$ and $h_2 = 0 \; m$.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/T_Dimensionnement d’une…_Solutions_Fig.3.jpg}}
\end{figure}

The moment at the base of the wall for this load case is $M=\frac{40 \cdot 4}{2} \cdot 4 \cdot \frac{1}{3} = 107 \; kNm$.

\subsection*{3}
\noindent
Using equilibrium of vertical forces, we know that $F_y$ is the total weight of the wall and the foundations. That is:
\[F_y = (0.3 \cdot 4 + 0.3 \cdot b) \cdot 25\]

\noindent
Similarly, we understand that $F_x$ is the shear force at the base of the wall. That is $F_x = \frac{40 \cdot 4}{2} = 80 \;kN$

The moment created by $F_x$ and $F_y$ around the base of the wall should be equal to $M$ in order to prevent the wall from rotating. That is to say:
\[F_x \cdot \frac{b}{2} - F_y \cdot 0.15 = M\]
or:
\[(0.3 \cdot 4 + 0.3 \cdot b) \cdot 25 - 80 \cdot 0.15 = 107\]
finally, we find:
\[b=4.0 \;m\]
