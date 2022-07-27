\subsection*{1}

\begin{itemize}
    \item Nombre d’éléments: 3
    \item Nombre d’équations d’équilibre par élément (dans un plan): 3
    \item Nombre d’équations d’équilibre: $N = 3 \cdot 3 = 9$
    \item Nombre de réaction d’appuis: 3
    \item Nombre de réactions aux nœuds: 6
    \item Nombre d'inconnues statiques: $U = 3 + 6 = 9$
    \item Système à N équations pour U inconnues, $U-N = 9-9=0$, le système est isostatique
\end{itemize}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.1.pdf}}
\end{figure}

Si l'on supprime le tirant nous avons:

\begin{itemize}
    \item Nombre d’éléments: 2
    \item Nombre d’équations d’équilibre par élément (dans un plan): 3
    \item Nombre d’équations d’équilibre: $N = 2 \cdot 3 = 6$
    \item Nombre de réaction d’appuis: 3
    \item Nombre de réactions aux nœuds: 2
    \item Nombre d'inconnues statiques: $U = 3 + 2 = 5$
    \item Système à N équations pour U inconnues, $U-N = 5-6=0$, la structure est instable
\end{itemize}

\subsection*{2}

La répartition de la charge étant symétrique et parallèle à l’axe vertical nous pouvons dire:

\[R_{Ay} = R_{By} = q_{neige} \cdot \frac{L}{2} = 2 \cdot \frac{17}{2} = 17 \; kN\]
\[R_{Ax} = R_{Bx} = 0\]

\subsection*{3}

Il est dans un premier temps nécessaire de rabattre la charge sur les pans de la ferme. L’angle entre la poutre principale de la ferme et le tirant $\alpha=arctan \left(\frac{2.5}{17/2}\right)$.\\

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.2.pdf}}
\end{figure}

\noindent
La charge de neige rabattue est alors $q_{neight,1} = 2 \cdot cos(\alpha) = 1.92 \; kN/m$.

On découpe ensuite la structure en deux parties et on pose nos équations d’équilibre. De plus nous savons que le tirant ne peut reprendre qu’un effort de traction ce qui réduit le nombre d’inconnues.\\

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.3.pdf}}
\end{figure}

\subsubsection*{Forces de liaison}

Sur la partie de droite:
\[\sum F_x = 0 = F_{x,sup} = F_{x,inf}\]
\[\sum F_y = 0 = F_{y,sup} + R_{B,y} - q_{neige} \cdot \frac{17}{2}\]
\[F_{y, sup} = -R_{B,y} + q_{neige} \cdot \frac{17}{2} = -17+2\cdot\frac{17}{2} = 0 \;kN\]
\[\sum M_{sommet} = 0 = R_{By} \cdot \frac{17}{2} - q_{neige}\cdot \frac{(17/2)^2}{2} + F_{x,inf} \cdot 2.5\]
\[F_{x,inf} = -28.9 \; kN\]
\[F_{x,sup} = -F_{x,inf} = 28.9 \; kN\]

\subsubsection*{Efforts dans le tirant}

Nous pouvons déjà conclure que, aucune charge n'étant appliquée sur le câble, l’effort de traction sera constant sur toute la longueur et donc $N = 28.9 \; kN$.

\subsubsection*{Efforts dans la poutre principale}

Nous avons alors système suivant.

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.4.pdf}}
\end{figure}

Afin de déterminer les efforts dans la poutre principale, nous devons décomposer les forces perpendiculairement et parallèlement au système d'axes local de la poutre:
\begin{itemize}
    \item $q_{neige,1,perp} = 1.92 \cdot cos(\alpha) = 1.84 \; kN/m$
    \item $q_{neige,1,para} = 1.92 \cdot sin(\alpha) = 0.541 \; kN/m$
\end{itemize}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.7.pdf}}
\end{figure}

L'effort normal au sommet est alors égal à la composante parallèle à l'élément de $F_{x,sup}$ soit 
\[N = -F_{x,sup} \cdot cos(\alpha) = -27.7 \; kN\]

L'effort tranchant au sommet est alors égal à la composante perpendiculaire à l'élément de $F_{x,sup}$ soit 
\[V = F_{x,sup} \cdot sin(\alpha)= 8.15 \; kN\]

Le moment au sommet est nul car il y a une rotule.

A mi travée, l'effort normal est 
\[N = -F_{x,sup} \cdot cos(\alpha) - q_{neige,1,para} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} = -30.1 \; kN\]

A mi travée, l'effort tranchant est 
\[V = F_{x,sup} \cdot sin(\alpha) - q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} = 0 \; kN\]

A mi travée, le moment est 
\[M = -F_{x,sup} \cdot sin(\alpha) \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} + q_{neige,1,perp} \cdpt \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} \cdot \frac{1}{2} = -18.1 \; kNm\]

A l'angle, l'effort normal est 
\[N = -F_{x,sup} \cdot cos(\alpha) - q_{nege,1,para} \cdot \frac{17/2}{cos(\alpha)} = -32.5 \; kN\]

A l'angle, l'effort tranchant est 
\[V = F_{x,sup} \cdot sin(\alpha) - q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)} = -8.15 \; kN\]

A l'angle, le moment est 
\[M = -F_{x,sup} \cdot sin(\alpha) \frac{17/2}{cos(\alpha)} + q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} = 0 \; kNm\]

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.8.pdf}}\\[1mm]
  \centering {Diagramme des moments}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.9.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.10.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal}
\end{figure}

\subsection*{4}

La force dans le tirant est relativement grande en comparaison des autres efforts dans la structure. Ce type de système devient avantageux lorsque l’on veut soulager les appuis de la structure en évitant ainsi de leur introduire une charge horizontale importante (le système isostatique est alors un cadre sur deux appuis fixes sans tirant). Pour donner un exemple, les murs en maçonnerie sont généralement très peu résistants dans leur axe transversal et ils ne peuvent généralement pas reprendre les efforts horizontaux engendrés par un système similaire sans tirant, c’est pourquoi dans le cas d’un bâtiment en briques avec un toit à deux pans il peut être préférable d’introduire un tirant tel que dans le système présenté.

\subsection*{5}

\begin{itemize}
    \item Nombre d’éléments: 3
    \item Nombre d’équations d’équilibre par élément (dans un plan): 3
    \item Nombre d’équations d’équilibre: $N = 3 \cdot 3 = 9$
    \item Nombre de réaction d’appuis: 4
    \item Nombre de réactions aux nœuds: 6
    \item Nombre d'inconnues statiques: $U = 4 + 6 = 10$
    \item Système à N équations pour U inconnues, $U-N = 10-9=1$, le système est hyperstatique de degré 1.
\end{itemize}

\subsection*{6}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.11.pdf}}
\end{figure}

Pour calculer l’effort dans le tirant on isole le nœud ou s’applique la charge. 
\begin{itemize}
    \item $Q_{spots} = 100 \; kg = 1 \; kN$
    \item Angle entre le câble et l'horizontale: $\beta = arctan \left(\frac{0.05}{17/2}\right) = 0.337^{\circ} $
\end{itemize}

La charge $Q_{spots}$ est reprise par les composantes verticales des forces de traction dans le câble. Le système étant symétrique nous pouvons en déduire que la force de traction à droite est égale à la force de traction à gauche dans le câble. Ainsi si $T$ est la force de traction dans le câble, $T_x$ sa composante horizontale et T$_y$ sa composante verticale, nous avons:

\[\sum F_y = 0 = -2 \cdot T_y + Q_{spots}\]
\[T_y = \frac{Q_{spots}}{2} = 0.5 \; kN\]
\[T = \frac{T_y}{sin(\beta)} = 85 \; kN\]
\[T_x = T \cdot cos(\beta) = 85 \; kN\]

\subsection*{7}

Le cas présenté dans cet exemple est un cas particulier de la statique. En effet les barres considérées dans la plupart des cas ont un comportement dit « linéaire ». Celles-ci peuvent en effet être soumises à des efforts en traction identiques aux efforts de compression ainsi qu’à des moments. Cependant les câbles sont des cas particuliers puisqu’ils ne peuvent pas reprendre d’efforts de compression ni de moments (ou alors négligeables). Il est dit qu’ils ont un comportement « non-linéaire ». Ainsi tant que les charges qui sont appliquées sur le cadre créent un effort de traction dans le câble, le calcul est « linéaire ». Si les charges appliquées sur le cadre engendrent une « compression » du câble, celui-ci ne pouvant pas reprendre cet effort on observe une déformation de la structure. Celle-ci peut se déformer jusqu’à effondrement ou rester en état d’équilibre intermédiaire mais pour vérifier cela il convient d’effectuer ce que l’on appelle un calcul « non-linéaire » qui est itératif.
Ainsi, l’exemple présenté est similaire à une nième étape du calcul itératif non-linéaire, la première étant un calcul avec un câble non déformé. 

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.12.pdf}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.6\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.13.pdf}}
\end{figure}

Cela revient au même que de comprimer le câble depuis l’extérieur. La « non-linéarité » du câble va permettre des déformations très importantes. Nous pouvons d’ailleurs vérifier ce phénomène de la même manière que pour la question 1 ; le système devient en effet un mécanisme lorsque le câble est « comprimé » ($U-N= 5-6=-1$) et il est alors nécessaire que la structure soit appuyée sur deux appuis fixes pour être isostatique.

\subsection*{8}

Le système expliqué à la question précédente montre que celui-ci est isostatique car l’on remplace le câble par des forces appliquées connues sur le cadre.

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.14.pdf}}\\[1mm]
  \centering {Diagramme des moments}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.16.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.15.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal}
\end{figure}

\subsection*{9}

Si la déformation (flèche) tend à être nulle, ou si l’angle du câble tend à être nul, alors la force de traction dans le câble tend vers l’infini. La composante verticale de cette force tend alors vers zéro et la composante horizontale tend vers l’infini, ce qui est physiquement impossible.

\subsection*{10}

Même avec une petite charge verticale appliquée au milieu d’un câble tendu entre deux points fixe, la tension engendrée dans le câble peut-être très grande. Il convient donc de faire très attention à ce genre de situation ou les efforts engendrés dans la structure peuvent être déterminants par la suite lors du dimensionnement.

Note : 
\begin{itemize}
    \item Dans cette situation, en réalité le système va s’adapter (et peut être se rompre) par l’augmentation de la flèche du câble. Il faut effectuer un calcul itératif non-linéaire
    \item Cela explique pourquoi, souvent, ce genre de système contient des « suspentes » pour soutenir le câble ou tirant et retransmettre les charges verticalement et non horizontalement
\end{itemize}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/I_Cadre avec…_Solutions_Fig.17.pdf}}
\end{figure}