## Question 1

<img src="https://latex.codecogs.com/svg.latex? xxx "/>

\subsection*{1} 

As $\frac{dM}{dx} = - V(x)$, we can compute the shear diagram by calculating the slope of the moment diagram on each continuous section. As a rule, if the moment diagram slopes downwards, $V$ is negative and if it slopes upwards, $V$ is positive.

For the sections where the moment diagram is linear, the slope is quickly computed using the values at the extremes. However, on the section where the moment diagram follows a second order parabola, we determine the expression of the moment and differentiate it to obtain the expression of the shear force. Other methods could also be used (property of the point of intersection of the tangents of a stretch of parabola).

We fix $x=0$ at the level of the third support. The expression of the moment diagram is:
\[M(x) = a+b\cdot x + c\cdot x^2\]
As we know the values of $M(x)$ at the third support, at the local maximum and at the fourth support, we can solve the following system:
\[
\systeme{M(0) = a = - \frac{q\cdot L^2}{8}, M(\frac{5 \cdot L}{8}) = a + b \cdot \frac{5 \cdot L}{8} + c \cdot \frac{25 \cdot L^2}{64} = \frac{9 \cdot q \cdot L^2}{128}, M(L) = a + b \cdot L + c \cdot L^2 = 0}
\]

We find: $M(x) = -\frac{q \cdot L^2}{8} + \frac{5 \cdot q \cdot L}{8} \cdot x - \frac{q}{2} \cdot x^2$

Therefore, $V(x) = -\frac{dM(x)}{dx} = -\frac{5 \cdot q \cdot L}{8} + q \cdot x$

We obtain the values at the extremities:

\[V(0) = -\frac{5}{8} \cdot q \cdot L\]
\[V(L) = \frac{3}{8} \cdot q \cdot L\]

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/D_Inverse problem…_Solutions_Fig.1}}
\end{figure}

\subsection*{2} 

A concentrated load applied on a beam causes a leap in the shear diagram with amplitude equal to the value of the force. To determine the direction of the concentrated load, the easiest way is to draw a small section of the beam and to draw the shear forces on either side. Using equilibrium of vertical forces, we instantly know the direction of the external load. An example of this procedure is given for the reaction at the second support.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/D_Inverse problem…_Solutions_Fig.2}}
\end{figure}

When the shear diagram is linear, its slope is the value of the distributed load as $\frac{dV}{dx} = -q(x)$.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/D_Inverse problem…_Solutions_Fig.3}}
\end{figure}

\subsection*{3} 

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/D_Inverse problem…_Solutions_Fig.4}}
\end{figure}


\subsection*{4}

\subsubsection*{Moment at point A}

We begin by placing a hinge at point A and externalising the moment, obtaining the mechanism sketched below. The virtual rotation $\delta\theta$ at the first support is used to express the rotation of the hinge at point A and the displacement of the external forces.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/D_Inverse problem…_Solutions_Fig.5}}
\end{figure}

Then we can calculate the internal and external virtual work:
\[\delta W_{int} = - M_A \cdot 2 \cdot \delta\theta\]
\[\delta W_{ext} = \frac{q\cdot L}{2} \cdot \frac{\delta\theta \cdot L}{2} - \frac{q\cdot L}{2} \cdot \frac{\delta\theta \cdot L}{4}\]

As $\delta W_{int} + \delta W_{ext} = 0$, we obtain:

\[M_A = \frac{1}{2} \cdot \left(  \frac{q\cdot L}{2} \cdot \frac{L}{2} - \frac{q\cdot L}{2} \cdot \frac{L}{4}\right) = \frac{q\cdot L^2}{16}\]

\subsubsection*{Moment at point B}

We place a hinge at point B and externalise the moment $M_B$, obtaining the mechanism sketched below. The virtual rotation $\delta\theta$ at the fourth support is used to express the rotation of the hinge at point B and the displacement of the external forces. The distributed load is reduced to 2 concentrated loads on either side of the hinge.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/D_Inverse problem…_Solutions_Fig.6}}
\end{figure}

\[\delta W_{int} = - M_B \cdot \left( \delta\theta + \frac{\delta\theta \cdot 3}{5} \right) = -M_B \cdot \frac{8\cdot \delta\theta}{5}\]

\[\delta W_{ext} = -\frac{q\cdot L}{2} \cdot \frac{\delta\theta \cdot 3}{5} \cdot \frac{L}{4} + \frac{5 \cdot q \cdot L}{8} \cdot \frac{\delta\theta \cdot 3}{5} \cdot \frac{5\cdot L}{16} + \cdot \frac{3 \cdot q \cdot L}{8} \cdot \delta\theta \cdot \frac{3 \cdot q \cdot L}{8} = \delta\theta \cdot \frac{9 \cdot q \cdot L^2}{80}\]

We obtain:

\[M_B = \frac{5}{8} \cdot  \frac{9 \cdot q \cdot L^2}{80}= \frac{9 \cdot q\cdot L^2}{128}\]
