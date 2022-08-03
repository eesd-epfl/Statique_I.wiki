\subsection*{1}

The structure is composed of 2 bars and 1 beam. There is one unknown per bar (axial force) and six per beam (axial force, two shear forces, torsional moment, two bending moments). There are 7 reaction forces. In total, the number of unknowns is: $2\cdot1+1\cdot6+7=15$.

We have three equations at our disposal at each hinge (sum of forces along each axis). There are 5 hinges and therefore the number of equations is: $5\cdot3 = 15$.

The number of unknowns is equal to the number of equilibrium equations at our disposal. It is not a mechanism. The structure is therefore isostatic.

\subsection*{2}

The structure is dislocated at the hinges and supports and the resulting reaction forces are represented. As the structure and loading are symmetrical, we know by intuition that $R_1$ and $R_2$ are null and that $R_3$ and $R_4$. Additionally, the forces in each of the two stays will be equal. Therefore $N=N'$.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/W_3D cable-stayed..._Solutions_Fig.1.jpg}}
\end{figure}

The equilibrium equations are formulated:

\[\sum F_y = 0:\:\:\:\: R_3 + R_4 - N_y - N_y'=2R_3-2N_y=0 \]
\[\sum F_z = 0:\:\:\:\: N_z+N_z'-qL=2N_z-qL=0 \]

Additionally, by using similitude of triangles $N_y$ and $N_x$ may be expressed as a function of $N_z$:

\[N_x = N_z\cdot\frac{L/2-a}{5}\]
\[N_y = N_z\cdot\frac{10}{5}=2N_z\]

We obtain:


\[N_z = \frac{qL}{2}\]
\[R_3 = N_y= 2N_z = qL\]
\[N_x = N_z\cdot\frac{L/2-a}{5}= \frac{qL}{2}\cdot\frac{L/2-a}{5}=\frac{qL}{10}\cdot(L/2-a)\]


\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/W_3D cable-stayed..._Solutions_Fig.2.jpg}}
\end{figure}

The internal forces are computed using equilibrium:

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/W_3D cable-stayed..._Solutions_Fig.3.jpg}}
\end{figure}

\subsection*{3}

We search for $a$ such that $M_{y,max}^+(a) = -M_{y,max}^-(a)$. We formulate and develop the equation as follows.

\[\frac{q(L/2)^2}{2}-\frac{qL}{2}\cdot(\frac{L}{2}-a) = -\frac{qa^2}{2}\]
\[\frac{L^2}{8}-\frac{L^2}{4}+\frac{aL}{2}+\frac{a^2}{2}=0\]
\[a^2+aL-L^2/4 =0\]
\[a=\frac{-L\pm \sqrt{L^2 +4 \cdot L^2/4}}{2} = \frac{\sqrt{2}-1}{2} \approx 0.207L = 4.1 \:m\]