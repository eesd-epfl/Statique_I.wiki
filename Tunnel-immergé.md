## Question 1

<img src="https://latex.codecogs.com/svg.latex? xxx "/>

\subsection*{1}

The following figure shows the distribution of the hydrostatic pressure applied on both tunnels. The depth $z_0$ is not known. It is therefore introduced as a variable. The hydrostatic pressure acts always orthogonal to the surface.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/G_Tunnel immergé_Solutions_Fig.1}}
\end{figure}
\subsection*{2}
\subsubsection*{Rectangular tunnel}

The hydrostatic pressure acting on the two sides of the tunnel is equal and opposite, i.e., the horizontal component of the hydrostatic pressure is zero. The hydrostatic pressure acting at the top is $z_0\cdot \gamma_e$ and at the bottom $(z_0+h_t)\cdot \gamma_e$ where $h_t$ is the tunnel height ($h_t=2.5$~m). The tunnel width is $b_t=3.5$~m. The resultant force per metre of tunnel length is therefore:
\[P=-z_0 \gamma_e b_t + (z_0+h_t) \, \gamma_e  b_t = \gamma_e h_t  b_t\]
With the dimensions of the tunnel, we obtain: 
\[P= \gamma_e h_t b_t = 10 kN/m^3 \cdot 2.5 m \cdot 3.5 m = 87.5 \:kN/m\]

\subsubsection*{Cylindrical tunnel}

We formulate hydrostatic pressure on a small slice of tunnel. 

\[\lVert p(\alpha)\lVert = (z_0+\Delta z)\gamma_e=(z_0+r(1-cos\alpha))\gamma_e\]
with $\Delta z = r(1-cos\alpha)$

\begin{figure}[H]
     \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/G_Tunnel immergé_Solutions_Fig.2}}
\end{figure}

As the horizontal component of the pressure is equal and opposite on both sides of the tunnel, we are only interested in the vertical component $p_v$.
\[p_v(\alpha) =- \lVert p(\alpha) \lVert cos\alpha = -cos\alpha(z_0+r(1-cos\alpha))\gamma_e\]

We integrate over the height of the tunnel to obtain the resultant force per metre of tunnel length:
\[P=2\int_{0}^{\pi} p_v(\alpha)\,r \,d\alpha\]
\[P=-2\gamma_er \int_{0}^{\pi} cos\alpha\,(z_0+r(1-\cos\alpha)) \,d\alpha\]
\[P=-2\gamma_er \int_{0}^{\pi} (z_0\,\cos\alpha + r\cos\alpha - r\cos^2\alpha) \,d\alpha\]
\[P=-2\gamma_er \left[ z_0\,\sin\alpha + r\sin\alpha - r \left(\frac{\sin2\alpha}{4} + \frac{\alpha}{2} \right) \right]_0^\pi\]
\[P=-2\gamma_er \left( -r \frac{\pi}{2}\right)=\pi r^2 \gamma_e\]

with $\int \cos^2\alpha \,d\alpha=\frac{\sin{2\alpha}}{4} + \frac{\alpha}{2}$

With the dimensions of the tunnel ($r=1.5 \:m$):
\[P = \pi r^2 \gamma_e = \pi \cdot 1.5^2m \cdot 10kN/m^3 = 70.7 \: kN/m\]

The resultant force is equal to the volume of the tunnel multiplied by the density of water. It acts upwards. In hydraulics, this force is referred to as Archimedes' buyant force. 

\subsection*{3}

The free body diagrams are given for both tunnels. They include the hydrostatic pressure, the selfweight of the tunnel $G_t$, the load applied within the tunnel $G_c$ and the forces in the cables $F_c$. The forces in the cables are divided by $6 \: m$ along the tunnel axis. All forces are therefore given in $kN/m$.

\begin{figure}[H]
     \centerline{\includegraphics[width=.89\paperwidth]{Figures_Solutions/G_Tunnel immergé_Solutions_Fig.3}}
\end{figure}

\subsubsection*{Rectangular tunnel}

We formulate equilibrium for a tunnel slice of $1 \:m$ depth. 

\[\sum F_y = -G_t - G_c - \frac{2}{6 m}\cdot F_c \cdot \sin 60^{\circ} + P = 0\]

The weight of the tunnel is (concrete: $\gamma_b = 25~kN/m^3$):

\[G_t = (2.5\cdot 3.5 - 2.0\cdot 3.0)\cdot 25 = 2.75 \cdot 25 = 68.75 \:kN/m\]

The distributed load in the tunnel is $G_c=10 \:kN/m$.

Solving for the cable force $F_c$:

\[F_c=\frac{6m}{2\cdot \sin 60^{\circ}}\cdot (P-G_t-G_c)= \frac{6m}{2\cdot \sin 60^{\circ}}\cdot (87.5 - 68.75 - 10) = 30.3\: kN\]

\subsubsection*{Cylindrical tunnel}

We formulate equilibrium for a tunnel slice of 1~m. 

\[\sum F_y = -G_t - G_c - \frac{2}{6 m}\cdot F_c \cdot \sin 60^{\circ} + P = 0\]

The weight of the tunnel is:

\[G_t = (\pi\cdot1.5^2 - \pi\cdot1.25^2)\cdot25 = 54.0 \:kN/m\]

Solving for the cable force $F_c$:

\[F_c=-\frac{6m}{2\cdot \sin 60^{\circ}}\cdot (P-G_t-G_c)= -\frac{6m}{2\cdot \sin 60^{\circ}}\cdot (70.7-54.0-10) = 23.2 kN\]
