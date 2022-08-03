\subsection*{1}

After dislocating the structure at the hinges, we see that it is composed of 13 bars and 2 beams. There is one unknown per bar (axial force) and six per beam (axial force, two shear forces, torsional moment, two bending moments). There are 8 reaction forces. In total, the number of unknowns is: $13\cdot1+2\cdot6+8=33$.

We have three equations at our disposal at each hinge (sum of forces along each axis). There are 11 hinges and therefore the number of equations is: $11\cdot3 = 33$.

The number of unknowns is equal to the number of equilibrium equations at our disposal. It is not a mechanism. The structure is therefore isostatic.

\subsection*{2}

As each of the two P/2 forces are acting in the same plane as the bars they activate, the static system may be simplified to the 2D static system sketched below.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/V_3D truss..._Solutions_Fig.1.jpg}}
\end{figure}
The reaction forces are easily computed. The internal forces are computed using the similitude of triangles:

\[N_1 = -\frac{P}{4} \cdot \frac{1}{3} \cdot \sqrt{3^2+5^2}=-\frac{50}{4} \cdot \frac{1}{3} \cdot \sqrt{3^2+5^2}=-24\:kN\]
\[N_2 = \frac{P}{4} \cdot \frac{1}{3} \cdot 5=\frac{50}{4} \cdot \frac{1}{3} \cdot 5=21\:kN\]

\subsection*{3}

To describe the effect of foce B, the static system may be simplified to the 2D static system sketched below.
\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/V_3D truss..._Solutions_Fig.2.jpg}}
\end{figure}

The reaction forces are easily computed. The internal forces are also computed using the similitude of triangles.

\subsection*{4}

The force T is not co-planar with the supports. Therefore, we have to consider the effect of the force in the whole structure. This can be done in a systematic way by solving a system of equations. However, a method based on intuition is used here. For this, we make use of several 2D simplified static systems to track the effect of $T$ on the structure. 

The moment-supporting frame is first singled out as shown below. A section is made at the level of the two hinges at the bottom of the frame and they are replaced with hinged supports. The reactions at these supports are $R_1$, $R_2$, $R_3$ and $R_4$. These reaction forces are later applied to the rest of the structure.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/V_3D truss..._Solutions_Fig.3.jpg}}
\end{figure}

The internal forces inside the frame are obtained through intuition: (i) the reactions forces are first computed using equilibrium equations; (ii) the deformed shape is drawn based on intuition and used to draw the shape of the moment diagram; (iii) the peak values of the moment diagram are obtained using equilibrium equations; (iv) the shear and axial forces diagrams are computed by differentiating the moment diagram and by using node equilibrium.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/V_3D truss..._Solutions_Fig.4.jpg}}
\end{figure}

The reaction forces of the frame are applied to the rest of structure. $R_2$ and $R_4$ act in the same plane as the forces $P/2$. The static system defined in question 2 can therefore be used to compute the internal forces produced by $R_2$ and $R_4$. As their value is the same but their direction opposite, they have opposite effects on both sides of the bridge. The internal forces computed for the "front" side defined above are represented below. For the "back" side, the signs need to be switched.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/V_3D truss..._Solutions_Fig.5.jpg}}
\end{figure}

$R_1$ and $R_3$ act in the same plane as force $B$ therefore the static system defined in question 3 may be used again. The axial forces obtained are represented below.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/V_3D truss..._Solutions_Fig.6.jpg}}
\end{figure}