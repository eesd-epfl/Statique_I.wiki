\subsection*{1}

The line of influence of the mid-span moment is obtained by placing a hinge at mid-span and introducing a unit rotation. In this case, we do not need the numerical values of the line of influence but only their shape to understand the functioning of the slabs and where to place the loads.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/Q_Design of…_Solutions_Fig.1.jpg}}
\end{figure}

For the line of influence of the moment at the support, we place a hinge and introduce a unit rotation over the support.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/Q_Design of…_Solutions_Fig.2.jpg}}
\end{figure}

For the line of influence of the shear force at the left-hand support, we introduce a unit displacement at the right-hand side of the support but keeping the lines parallel as differential rotation is not permitted.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/Q_Design of…_Solutions_Fig.3.jpg}}
\end{figure}

\subsection*{2}

When the slab is $25 \; cm$ thick, its weight for a 1 meter deep slice is $0.25 \cdot 25 = 6.25 \; kN/m$. Similarly, when it becomes $45 \; cm$ thick, it weights $0.45 \cdot 25 = 11.25 \; kN/m$. Therefore, the self-weight of the slab can be modelled with the following load. 

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/Q_Design of…_Solutions_Fig.4.jpg}}
\end{figure}

To simplify the calculations, we can average this load over the length of the slab. The total load is:
\[G = 6.25 \cdot (1.9+1.25 \cdot 2) + 11.25 \cdot (2 \cdot 0.5) + 4 \cdot 0.9 \cdot \frac{11.25+6.25}{2} = 70.25 \;kN\]
Therefore, the average distributed load is:
\[g = \frac{G}{L} = \frac{70.25}{9} = 7.8 \;kN/m\]

\subsection*{3}

To determine the most unfavourable placement of lanes, we follow these steps:
\begin{itemize}
    \item We place only lanes where their load is unfavourable
    \item We always place the heavier lane (Lane 3) where it has the most important effect
    \item In general, the heaviest loads are the concentrated axle forces. When possible, one of the axle load should be placed at the maximum of the line of influence to have the most important effect. However, in the cases where the line of influence is symmetrical (e.g. for mid-span moment lines of influence), the same effect is achieved by placing the load symmetrically around the maximum.
\end{itemize}

The following determinant placement of loads were found (from left to right: mid-span moment, moment at the support, shear force).

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/Q_Design of…_Solutions_Fig.6.jpg}}
\end{figure}

\subsection*{4}

To calculate the design mid-span moment, the loads we place on the beam are: the averaged self-weight of $7.8 \;kN/m$, the asphalt load of $3 \;kN/m$, the distributed traffic loads $8.1 \;kN/m$ and the two axle loads $\frac{Q}{2} = 135\;kN$.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/Q_Design of…_Solutions_Fig.5.jpg}}
\end{figure}

We first calculate the reaction forces:
\[R=\frac{10.8\cdot 9 + 8.1 \cdot 3 + 135 \cdot 2}{2} = 196 \; kN\]
We can then calculate the mid-span moment by making a section at mid-span and using equilibrium of one of the fragments:
\[M = -10.8 \cdot \frac{\left(2.4+0.6+3/2\right)^2}{2} + 196 \cdot \left(0.6 + 3/2\right)- 8.1 \cdot \frac{\left(3/2\right)^2}{2} - 135 \cdot 2/2 = 158 \; kNm\]

\subsection*{5}

This type of model is very appropriate for distributed forces (both dead weight and distributed traffic loads). However, it is not entirely realistic when we model concentrated traffic loads. 

Here we make the assumption that the concentrated forces are distributed on the $1 \; m$ thick slice of slab. In reality, they act on a square of $40\cdot 40 \;cm$. Therefore the behaviour of the slab is very different than for distributed loads. The concentrated loads will be supported in several directions and a diffusion of the moment will take place over the depth of the slab. 

Therefore, to take these loads into account, we need a 2D model of the slab which will give us the moments produced in the slab in all directions. However, the model we used can still be used for distributed loads and the effects can be summed afterwards for the design. 