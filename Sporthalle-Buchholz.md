\subsection*{1}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.1.pdf}}
\end{figure}

\subsection*{2}

Nombre d'éléments: 3


Nombre d'équations d'équilibre par élément (dans un plan): 3

Nombre d'équations d'équilibre N = 3 x 3 = 9


Nombre de réaction d'appuis: 6

Nombre de réactions aux nœuds: 4

 Nombre d'inconnues statiques U = 6 + 4 = 10
  

Système à N équations pour U inconnues U -- N = 10 -- 9 = 1 système
hyperstatique de degré 1

\subsection*{3}

Cette donnée supplémentaire élimine une inconnue dans le système
d'équations d'équilibre. Le nombre d'inconnues de réaction d'appuis
passe alors de 6 à 5. Ainsi le nombre d'équations d'équilibre est égal
au nombre d'inconnues et le système peut alors être résolu de la même
manière qu'un système isostatique.


\subsection*{4}

Nous avons donc:
\[V_{B} = 41.35\ kN\]
\[H_{A} = 0\ kN\]


Pour résoudre le problème, Il faut séparer le système en 3
sous-systèmes, en effectuant une coupe en D et en F et en extériorisant
les forces au droit de ces rotules. Nous obtenons alors 9 équations
d'équilibre pour 8 inconnues (2 réactions verticales, 2 horizontales, 2
forces en D et 2 en F).

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.2.pdf}}\\[1mm]
  \centering {Diagramme des moments}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.3.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.4.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.5.pdf}}\\[1mm]
  \centering {Réactions d'appuis}
\end{figure}

\subsection*{5}

Nous avons donc la répartition de charge de neige suivante,

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.6.pdf}}
\end{figure}

Nous savons que,
\[V_{A} = 4.37\ kN\]
\[V_{B} = 30.41\ kN\]
\[V_{C} = 26.72\ kN\]

et de l'exercice précédent,
\[H_{A} = 0\ kN\]

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.7.pdf}}\\[1mm]
  \centering {Diagramme des moments}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.8.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.9.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.10.pdf}}\\[1mm]
  \centering {Réactions d'appuis}
\end{figure}

\subsection*{6}

Nous voyons que la partie droite de la structure (à droite du point F)
est soumise aux mêmes efforts que dans la question précédente. La rotule
au point F rend en effet la partie droite de la structure quasiment
indépendante vis-à-vis de la partie de gauche. La charge verticale étant
restée quasiment identique, les efforts dans cette partie n'ont en effet
quasiment pas varié.

La partie de gauche est, quant à elle, dépendante des charges qui lui
sont appliquées directement mais aussi des charges qui sont appliquées
sur la partie de droite car celle-ci est appuyée par le biais de la
rotule en F sur la partie gauche de la structure.

\subsection*{7}

Nous voyons tout de suite au point que la colonne de gauche est
«soulagée» par l'application d'une charge plus importante sur la
travée principale. Nous pouvons donc en déduire que cet effet sera
encore plus important dans le cas où la charge de neige est totalement
supprimée de la travée de gauche. Si l'on fait l'hypothèse que la
variation est linéaire, ce qui n'est pas le cas mais donne une
estimation, on peut même supposer que l'effort dans la colonne n'est
plus de la compression mais de la traction.

Nous pouvons vérifier cela dans la note donnée au point b., dans
laquelle nous donnons la solution où la colonne est soumise à un effort
de traction sous charge de neige. En réalité le poids propre de la
structure viendra certainement compenser l'effort de traction dans le
cas présent mais il est important de vérifier tous les cas possibles
lors d'un dimensionnement.

\subsection*{8}

Une première approche simple avec des inerties constantes est importante
pour comprendre le fonctionnement global de cette structure. Cette
première approche est rapide et permet de tirer certaines conclusions
quant à la répartition des efforts. Il est cependant important de
comprendre que plus les variations d'inertie sont grandes, et plus la
structure est hyperstatique, plus le modèle et les résultats obtenus
sont erronés. C'est pourquoi il est alors important dans un deuxième
temps d'effectuer une vérification en considérant les sections
variables.

Le fait d'augmenter les inerties aux angles de cadre a pour conséquence
d'attirer encore plus les moments à ces endroits (les efforts se
concentrent aux endroits les plus rigides). Par conséquent, il est
probable que le moment en travée de la portée de 27 m va diminuer et se
reporter sur les nœuds E et G, i.e. moments négatifs plus élevés. Il
n'est pas possible de mieux connaître la répartition des efforts sans
modèle de calcul avec inerties variables.

Note: Ci-après les calculs de la question 4 en
tenant compte des inerties variables.

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.21.pdf}}\\[1mm]
  \centering {Modèle à inerties variables}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.22.pdf}}\\[1mm]
  \centering {Diagramme des moments}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.23.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/K_Sporthalle Buchholz_Solutions_Fig.24.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal}
\end{figure}

Nous voyons dans la comparaison entre les résultats obtenus à la
question 4 et ceux obtenus ici que, comme nous le pensions, plus
l'inertie d'un élément ou d'une partie d'élément est grande (et par la
même la rigidité) plus celui-ci attirera les efforts. Dans le cas
présent, les angles de cadre ont une inertie plus grande et reprennent
donc plus d'efforts que dans un modèle avec inerties constantes. On
passe de 82.89 kNm en travée à 73.20 kNm. C'est l'angle de cadre de
droite, nœud G, qui voit son moment augmenter le plus, de 96.56 kNm à
121.23 kNm.

C'est la raison pour laquelle il ne faut pas négliger cette deuxième
étape, car si les angles de cadres ont étés dimensionnés selon les
calculs du modèle à inertie constante dans une première étape, il se
peut que les efforts supplémentaires obtenus après une vérification à
l'aide d'un modèle à inertie variable invalident le dimensionnement
réalisé à la première étape. Le dimensionnement/vérification est donc un
processus itératif.