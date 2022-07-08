## Question 1
For a cantilever beam, we know the following:
* at the fixed end, the moment is maximum
* at the free end, the moment is 0
* if the load is uniformly distributed, the moment diagram follows a second order parabola
* instinctively, we know that the beam will bend downwards so the diagram should be drawn upwards of the beam
* if we replace the distributed load by an equivalent concentrated load $q\cdot L$, we can calculate the maximum moment: $M_{max} = q \cdot L \cdot \frac{L}{2} = 25 \; kNm$
* if the load is uniformly distributed, the shear diagram will be linear
* knowing that $\frac{dM}{dx} = -V(x)$, it implies that if the moment diagram has a negative slope, the shear force is negative
* the maximum value of the shear diagram is $V_{max} = q \cdot L = 10 \; kN$

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.1.jpg}}
\end{figure}

## Question 2

First, we compute the reaction forces:
* the equivalent concentrated force is $\frac{q \cdot L}{2} = 5 \; kN$
* it is located at a distance $\frac{1}{3} \cdot L = 1.7 \; m$ from the left support
* using equilibrium, we find the following reactions:

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force..._Solutions_Fig.2}}
\end{figure}

When a beam is subjected to distributed loads, it is good practice to first draw the shear diagram as it tells us where the maximum moment will be.
* as the distributed load is triangular, the shear diagram is a second order parabola
* as $\frac{dV}{dx}= -q $, the slope of the shear diagram is maximum at the left support and $0$ at the right support.
* we need to solve the following equation to determine where the shear force is 0:
    
    \begin{figure}[H]
    \centerline{\includegraphics[width=0.3\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.3.jpg}}
    \end{figure}

    \[R_{left} - \frac{q+(q-0.4 \cdot x)}{2} \cdot x=0\]
    
    we obtain $x=2.1 \; m$

Then, we can draw the bending moment diagram.

* it will follow a third order parabola
* the moment is 0 at extremities
* the maximum is obtained when $V=0$, which is at $x=2.1 \; m$
* we can calculate: 
    \[M_{max} = R_{left} \cdot 2.1 - \frac{(q-0.4 \cdot 2.1) \cdot 2.1^2}{2} - \frac{0.4 \cdot 2.1^2}{2} \cdot \frac{2\cdot 2.1}{3} = 3.1 \; kNm \]

\begin{figure}[H]
\centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.4.jpg}}
\end{figure}

## Question 3

For this kind of situations, the easiest is to use the principle of superposition. We begin by treating the case where the beam is only subjected to the concentrated load.

* First, we calculate the reactions using equilibrium:
    
    \begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.5.jpg}}
    \end{figure}
    
* then the shear and moment diagrams are easily computed:
    
    \begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.6.jpg}}
    \end{figure}
    

Then we can treat the case where the beam is only subjected to the distributed load.

* the reactions are easily computed
    
    \begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.7.jpg}}
    \end{figure}
    
* the shear and bending moment diagrams are also easily computed
    
    \begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.8.jpg}}
    \end{figure}

Finally, we can sum up the diagrams.

* to find where the maximum of the moment diagram will be, we have to find where the shear force is $0$. Using the shear diagram, we easily find it is $1.8 \; m$ away from the right support.

\begin{figure}[H]
\centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.9.jpg}}
\end{figure}
    
    
## Question 4

First, we use a simple equilibrium of moment to calculate the reaction forces.

One way of looking at it is simply to see that the moment created by $F$ is $M = F \cdot 1 = 1 \;kNm$ and it has to be balanced by two vertical forces at the supports which are $5 \; m$ apart. These forces are of opposite direction and have a value $R = \frac{M}{5} = 2 \; kN$. Their direction at each support is found instinctively by feeling how the system wants to move. In this case, the right support wants to go downwards and the left one upwards. The horizontal forces can only be supported by the left support as the other one is sliding.

\begin{figure}[H]
\centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.10.jpg}}
\end{figure}

When there are only concentrated loads on the system, it is usually a good idea to start by drawing the moment diagram and then to use it to draw the shear diagram. If the moment diagram slopes downwards, the shear force is negative, else it is positive.

\begin{figure}[H]
\centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/B_Internal force…_Solutions_Fig.11.jpg}}
\end{figure}