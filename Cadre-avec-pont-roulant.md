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
<img src="https://latex.codecogs.com/svg.latex? \sum_{}^{}F_{y,Q} = 0 = R_{C,y} - Q_{y} + V \rightarrow V = - R_{C,y} + Q_{y} = - 29.4 + 45= 15.6\ kN "/>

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

### Diagramme des moments (pont roulant)

![J_Cadre avec…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181192825-149ef704-dc8a-4753-afb4-4461322da60a.jpg)
### Diagramme de l’effort tranchant (pont roulant)

![J_Cadre avec…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181192811-7e85d74f-554a-4f45-90b7-d65698809da4.jpg)
### Diagramme de l’effort normal (pont roulant)

![J_Cadre avec…_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/181192785-4b00cfc3-0299-4ba3-a799-07fe773d8991.jpg)
### Diagramme des moments (cadre)

![J_Cadre avec…_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/181192742-26be7510-8558-477a-9cb3-4eb1db0c4096.jpg)
### Diagramme de l’effort tranchant (cadre)

![J_Cadre avec…_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/181192725-a632173d-21f1-4ea6-b168-c05ce28fd0da.jpg)
### Diagramme de l’effort normal (cadre)

![J_Cadre avec…_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/181192711-a6c49902-0a5e-4286-9f94-27edb888dace.jpg)

## Question 4
![J_Cadre avec…_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/181192683-f4b59e46-033a-45c8-9503-9d0423a828a2.jpg)

## Question 5
### Diagramme des moments
![J_Cadre avec…_Solutions_Fig 8](https://user-images.githubusercontent.com/92794615/181192632-ccc3e721-27de-486a-b2e1-e95716b7200d.jpg)
### Diagramme de l’effort tranchant
![J_Cadre avec…_Solutions_Fig 9](https://user-images.githubusercontent.com/92794615/181192610-6832485c-f112-4655-9a84-ce2467ec8693.jpg)
### Diagramme de l’effort normal
![J_Cadre avec…_Solutions_Fig 10](https://user-images.githubusercontent.com/92794615/181192589-c9302499-94f3-41d7-af57-ae24565888a8.jpg)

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
![J_Cadre avec…_Solutions_Fig 11](https://user-images.githubusercontent.com/92794615/181192507-9e30527b-fd29-4c42-a23b-834cb8c16d18.jpg)

## Question 8
### Diagramme des moments (cadre)
![J_Cadre avec…_Solutions_Fig 12](https://user-images.githubusercontent.com/92794615/181192494-885eab14-0372-4a4e-8dd6-7e8376d47e31.jpg)
### Diagramme des moments (pont roulant et corbeaux)

![J_Cadre avec…_Solutions_Fig 13](https://user-images.githubusercontent.com/92794615/181192463-4825a5c2-3b93-4812-afa8-5c5502dbacba.jpg)
### Diagramme de l’effort tranchant (cadre)
![J_Cadre avec…_Solutions_Fig 14](https://user-images.githubusercontent.com/92794615/181192436-5dbce21f-d462-4c2e-b5a7-f9da975ced9d.jpg)
### Diagramme de l’effort tranchant (pont roulant et corbeaux)
![J_Cadre avec…_Solutions_Fig 15](https://user-images.githubusercontent.com/92794615/181192419-cffe8beb-63a5-4ade-8e6e-2b8b75b9f631.jpg)
### Diagramme de l’effort normal (cadre)
![J_Cadre avec…_Solutions_Fig 16](https://user-images.githubusercontent.com/92794615/181192393-a2b3ed88-c88d-4eac-a877-96c610d3c70c.jpg)
### Diagramme de l’effort normal (pont roulant et corbeaux)
![J_Cadre avec…_Solutions_Fig 17](https://user-images.githubusercontent.com/92794615/181192379-b9a5d1b9-9ec5-44a3-990e-dadc76d65101.jpg)

## Question 9

Les efforts engendrés par des charges dynamiques peuvent être très
importantes. Ici par exemple, la force de freinage du pont roulant
engendre des moments beaucoup plus importants dans les angles du cadre
et sont donc déterminants pour le dimensionnement de la structure.
