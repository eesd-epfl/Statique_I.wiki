## Question 1

* Nombre d’éléments: 2
* Nombre d’équations d’équilibre par élément (dans un plan): 3
* Nombre d’équations d’équilibre: <img src="https://latex.codecogs.com/svg.latex? N = 2 \cdot 3 = 6 "/>
* Nombre de réaction d’appuis: 3
* Nombre de réactions aux nœuds: 3
* Nombre d'inconnues statiques: <img src="https://latex.codecogs.com/svg.latex? U = 3 + 3 = 6 "/>
* Système à N équations pour U inconnues, <img src="https://latex.codecogs.com/svg.latex? U-N = 6-6=0 "/>, le système est isostatique

Il est possible de tirer rapidement la même conclusion en observant le fait que le pont roulant est une poutre simple dont les réactions d’appuis sont des forces appliquées à un cadre appuyé comme une poutre simple. Ce sont donc deux systèmes isostatiques.

## Question 2

<img src="https://latex.codecogs.com/svg.latex? 4.5 \; to = 4500 \; kg = 45 \; kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum F_x = 0 =R_{A,x} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum M_{z,A} = 0 = -(9+0.5) \cdot Q_y +27 \cdot R_{By} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{By} = 15.8 \; kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum F_y = 0 = R_{A,y} + R_{B,y} - Q_y "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{Ay} = 29.2 \; kN "/>

## Question 3

Pour cette question nous allons procéder au calcul en deux étapes~: Dans
une première étape nous allons calculer les efforts dans le pont roulant
qui agit comme une poutre simple. Les réactions d'appuis du pont roulant
seront ensuite introduites sur la structure comme des forces
extérieures.

### Réactions d'appuis dues au pont roulant

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x} = 0 = R_{C,x} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,C} = 0 = - 9*Q_{y} + 26*R_{\text{Dy}} \rightarrow R_{\text{Dy}} = \frac{9*Q_{y}}{26} = 15.6\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y} = 0 = R_{C,y} + R_{D,y} - Q_{y} \rightarrow R_{C} = Q_{y} - R_{D,y} = 45 - 15.6 = 29.4\ kN "/>

### Efforts au point C

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,C} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,C} = 0 = - R_{C,y}*0 + M \rightarrow M = 0\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,C} = 0 = R_{C,y} + V \rightarrow V = - R_{C,y} = - 29.4\ kN "/>

### Efforts à gauche du point d'application de la charge

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,Q} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,Q} = 0 = {- R}_{C,y}*9 + Q_{y}*0 + M \rightarrow M = 29.4*9 = 265\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,Q} = 0 = R_{C,y} + V \rightarrow V = - R_{C,y} = - 29.4\ kN "/>

### Efforts à droite du point d'application de la charge

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,Q} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,Q} = 0 = {- R}_{C,y}*9 + Q_{y}*0 + M \rightarrow M = 29.4*9 = 265\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,Q} = 0 = R_{C,y} - Q_{y} + V \rightarrow V = - R_{C,y} + Q_{y} = - 29.4 + 45 = 15.6\ kN "/>

### Efforts au point D

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,D} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,D} = 0 = {- R}_{C,y}*26 + Q_{y}*17 + M \rightarrow M = 29.4*26 - 45*17 = 0\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,D} = 0 = R_{C,y} + V \rightarrow V = - R_{C,y} = - 29.4\ kN "/>

### Efforts à droite du point E

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,E} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,E} = 0 = R_{C,y}*0.5 - M \rightarrow M = 29.4*0.5 = 14.7\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,E} = 0 = R_{C,y} + V \rightarrow V = - R_{C,y} = - 29.4\ kN "/>

### Efforts en bas du point E

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,E} = 0 = V \rightarrow V = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,E} = 0 = M \rightarrow M = 0\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,E} = 0 = R_{A,y} + N \rightarrow N = - R_{A,y} = - 29.2\ kN "/>

### Efforts en haut du point E

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,E} = 0 = V \rightarrow V = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,E} = 0 = M - R_{C,y}*0.5 \rightarrow M = 29.4*0.5 = 14.7\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,E} = 0 = R_{A,y} - R_{C,y} + N \rightarrow N = - R_{A,y} + R_{C,y} = - 29.2 + 29.4 = 0.2\ kN "/>

### Efforts en bas du point G

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,G} = 0 = V \rightarrow V = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,G} = 0 = M - R_{C,y}*0.5 \rightarrow M = 29.4*0.5 = 14.7\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,G} = 0 = R_{A,y} - R_{C,y} + N \rightarrow N = - R_{A,y} + R_{C,y} = - 29.2 + 29.4 = 0.2\ kN "/>

### Efforts à droite du point G

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,G} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,G} = 0 = M - R_{C,y}*0.5 \rightarrow M = 29.4*0.5 = 14.7\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,G} = 0 = R_{A,y} - R_{C,y} - V \rightarrow V = R_{A,y} - R_{C,y} = 29.2 - 29.4 = - 0.2\ kN "/>

### Efforts à gauche du point H

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,H} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,H} = 0 = M - R_{D,y}*0.5 \rightarrow M = 15.6*0.5 = 7.8\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,H} = 0 = R_{B,y} - R_{D,y} + V \rightarrow V = {- R}_{B,y} + R_{D,y} = - 15.8 + 15.6 = - 0.2\ kN "/>

### Efforts en bas du point H

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,H} = 0 = V \rightarrow V = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,H} = 0 = M + R_{C,y}*0.5 \rightarrow M = - 15.6*0.5 = - 7.8\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,H} = 0 = R_{A,y} - R_{C,y} + N \rightarrow N = - R_{A,y} + R_{C,y} = - 29.2 + 29.4 = 0.2\ kN "/>

### Efforts à gauche du point F

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,F} = 0 = N \rightarrow N = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,F} = 0 = R_{D,y}*0.5 + M \rightarrow M = - 15.6*0.5 = - 7.8\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,F} = 0 = R_{D,y} - V \rightarrow V = R_{D,y} = 15.6\ kN "/>

### Efforts en bas du point F

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,F} = 0 = V \rightarrow V = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,F} = 0 = M \rightarrow M = 0\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,F} = 0 = R_{B,y} + N \rightarrow N = - R_{A,y} = - 29.2\ kN "/>

### Efforts en haut du point F

<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{x,F} = 0 = V \rightarrow V = 0\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}M_{z,F} = 0 = M + R_{C,y}*0.5 \rightarrow M = - 15.6*0.5 = - 7.8\ kNm "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,F} = 0 = {- R}_{B,y} + R_{D,y} + N \rightarrow N = R_{B,y} - R_{D,y} = 29.2 - 29.4 = - 0.2\ kN "/>

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.1.pdf}}\\[1mm]
  \centering {Diagramme des moments (pont roulant)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.2.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant (pont roulant)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.3.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal (pont roulant)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.4.pdf}}\\[1mm]
  \centering {Diagramme des moments (cadre)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.5.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant (cadre)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.7.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal (cadre)}
\end{figure}

## Question 4

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.6.pdf}}
\end{figure}

## Question 5

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.8.pdf}}\\[1mm]
  \centering {Diagramme des moments}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.9.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.10.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal}
\end{figure}

## Question 6
Les charges de vent peuvent créer des dépressions importantes. Les
structures en acier étant généralement légères (en comparaison des
structures en béton armé par exemple), celles-ci peuvent être sujettes à
des efforts de traction importants qui risqueraient de générer des
instabilités globales. Par exemple, dans la réalité, les appuis sont
principalement dimensionnés pour reprendre des efforts de compression et
non de traction et de telles situations peuvent être critiques et il est
important de considérer les efforts de traction engendrés par le vent.

## Question 7

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.11.pdf}}
\end{figure}

## Question 8

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.12.pdf}}\\[1mm]
  \centering {Diagramme des moments (cadre)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.13.pdf}}\\[1mm]
  \centering {Diagramme des moments (pont roulant et corbeaux)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.14.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant (cadre)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.15.pdf}}\\[1mm]
  \centering {Diagramme de l'effort tranchant (pont roulant et corbeaux)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.16.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal (cadre)}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=\paperwidth]{Figures_Solutions/J_Cadre avec…_Solutions_Fig.17.pdf}}\\[1mm]
  \centering {Diagramme de l'effort normal (pont roulant et corbeaux)}
\end{figure}

## Question 9

Les efforts engendrés par des charges dynamiques peuvent être très
importantes. Ici par exemple, la force de freinage du pont roulant
engendre des moments beaucoup plus importants dans les angles du cadre
et sont donc déterminants pour le dimensionnement de la structure.
