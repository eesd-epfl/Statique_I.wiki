## Question 1

<img src="https://latex.codecogs.com/svg.latex? xxx "/>

\subsection*{1}

First, the lateral distributed load exerted by the liquids should be computed. These loads are triangular with slope $\gamma_. \cdot g$. We perform the calculation on an assumed 1 m long representative segment. The maximum values (at the bottom of the tank) are:
\begin{itemize}
    \item left: $q_{1, max} = \gamma_1 \cdot g \cdot h_1 = 1.0 \cdot 10^3 \cdot 10 \cdot 1.0 = 10.0 \; kN/m$
    \item right: $q_{2, max} = \gamma_2 \cdot g \cdot h_2 = 0.9 \cdot 10^3 \cdot 10 \cdot 0.8 = 7.2 \; kN/m$
\end{itemize}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/F_Trappe séparant…_Solutions_Fig.1.jpg}}
\end{figure}

As we only focus on the trap door, we can cut around it and calculate the extremity values.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/F_Trappe séparant…_Solutions_Fig.2.jpg}}
\end{figure}

\subsection*{2}

The first step is to replace the distributed loads by equivalent concentrated loads. It is easier to separate the distributed load into a uniform load and a triangular load using the principle of superposition as the position of the concentrated loads can be found more quick this way than calculating based on a trapesoid.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/F_Trappe séparant…_Solutions_Fig.3.jpg}}
\end{figure}

Using equilibrium around the $x$ axis, we see that the resultant will have values: $2.1 + 0.5 - 1.4 - 0.4 = 0.8 \; kN$. Now, to determine the position $z$ of the resultant, we use the fact that the moment created by the group of force at the foot of the trap door should be the same as the one created by the resultant.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/F_Trappe séparant…_Solutions_Fig.4.jpg}}
\end{figure}

\[0.5 \cdot 0.1 - 0.4 \cdot 0.1 + 2.1 \cdot 0.15 - 1.4 \cdot 0.15 = R \cdot z\]
\[z = 0.14 \; m\]

\subsection*{3}

The static system of the trap door with the resulting external load is as follow.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/F_Trappe séparant…_Solutions_Fig.5.jpg}}
\end{figure}

The moment at point A is: $M_A = R \cdot (0.3 - 0.14) = 0.13 \; kNm$
