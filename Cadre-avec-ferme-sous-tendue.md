## Question 1

* Nombre d’éléments: 3
* Nombre d’équations d’équilibre par élément (dans un plan): 3
* Nombre d’équations d’équilibre: <img src="https://latex.codecogs.com/svg.latex? N = 3 \cdot 3 = 9 "/>
* Nombre de réaction d’appuis: 3
* Nombre de réactions aux nœuds: 6
* Nombre d'inconnues statiques: <img src="https://latex.codecogs.com/svg.latex? U = 3 + 6 = 9 "/>
* Système à N équations pour U inconnues, <img src="https://latex.codecogs.com/svg.latex? U-N = 9-9=0 "/>, le système est isostatique

![I_Cadre avec…_Solutions_Fig 1(1)](https://user-images.githubusercontent.com/92794615/181184934-682f25ca-e9c7-44f8-83fb-036cbfe1c29a.jpg)

Si l'on supprime le tirant nous avons:

* Nombre d’éléments: 2
* Nombre d’équations d’équilibre par élément (dans un plan): 3
* Nombre d’équations d’équilibre: <img src="https://latex.codecogs.com/svg.latex? N = 2 \cdot 3 = 6 "/>
* Nombre de réaction d’appuis: 3
* Nombre de réactions aux nœuds: 2
* Nombre d'inconnues statiques: <img src="https://latex.codecogs.com/svg.latex? U = 3 + 2 = 5 "/>
* Système à N équations pour U inconnues, <img src="https://latex.codecogs.com/svg.latex? U-N = 5-6=0 "/>, la structure est instable

## Question 2

La répartition de la charge étant symétrique et parallèle à l’axe vertical nous pouvons dire:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{Ay} = R_{By} = q_{neige} \cdot \frac{L}{2} = 2 \cdot \frac{17}{2} = 17 \; kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{Ax} = R_{Bx} = 0 "/>

## Question 3

Il est dans un premier temps nécessaire de rabattre la charge sur les pans de la ferme. L’angle entre la poutre principale de la ferme et le tirant <img src="https://latex.codecogs.com/svg.latex? \alpha=arctan \left(\frac{2.5}{17/2}\right) "/>.

![I_Cadre avec…_Solutions_Fig 2(1)](https://user-images.githubusercontent.com/92794615/181185012-1f1359d0-6216-4a0c-a8dc-53d5a3c2344c.jpg)

La charge de neige rabattue est alors <img src="https://latex.codecogs.com/svg.latex? q_{neight,1} = 2 \cdot cos(\alpha) = 1.92 \; kN/m "/>.

On découpe ensuite la structure en deux parties et on pose nos équations d’équilibre. De plus nous savons que le tirant ne peut reprendre qu’un effort de traction ce qui réduit le nombre d’inconnues.

![I_Cadre avec…_Solutions_Fig 3(1)](https://user-images.githubusercontent.com/92794615/181185047-566dc1f2-5e64-4c66-90ff-12188b039060.jpg)

### Forces de liaison

Sur la partie de droite:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum F_x = 0 = F_{x,sup} = F_{x,inf} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum F_y = 0 = F_{y,sup} + R_{B,y} - q_{neige} \cdot \frac{17}{2} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? F_{y, sup} = -R_{B,y} + q_{neige} \cdot \frac{17}{2} = -17+2\cdot\frac{17}{2} = 0 \;kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum M_{sommet} = 0 = R_{By} \cdot \frac{17}{2} - q_{neige}\cdot \frac{(17/2)^2}{2} + F_{x,inf} \cdot 2.5 "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? F_{x,inf} = -28.9 \; kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? F_{x,sup} = -F_{x,inf} = 28.9 \; kN "/>

### Efforts dans le tirant

Nous pouvons déjà conclure que, aucune charge n'étant appliquée sur le câble, l’effort de traction sera constant sur toute la longueur et donc <img src="https://latex.codecogs.com/svg.latex? N = 28.9 \; kN "/>.

### Efforts dans la poutre principale

Nous avons alors système suivant.

![I_Cadre avec…_Solutions_Fig 4(1)](https://user-images.githubusercontent.com/92794615/181185071-d0bf8975-1f38-475d-ac4d-cf6b9b31e603.jpg)

Afin de déterminer les efforts dans la poutre principale, nous devons décomposer les forces perpendiculairement et parallèlement au système d'axes local de la poutre:

* <img src="https://latex.codecogs.com/svg.latex? q_{neige,1,perp} = 1.92 \cdot cos(\alpha) = 1.84 \; kN/m "/>
* <img src="https://latex.codecogs.com/svg.latex? q_{neige,1,para} = 1.92 \cdot sin(\alpha) = 0.541 \; kN/m "/>

![I_Cadre avec…_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/181185111-4489bef7-edc7-4b1b-8ec0-0695032dfe8f.jpg)

L'effort normal au sommet est alors égal à la composante parallèle à l'élément de <img src="https://latex.codecogs.com/svg.latex? F_{x,sup} "/> soit 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? N = -F_{x,sup} \cdot cos(\alpha) = -27.7 \; kN "/>
<br/><br/>
L'effort tranchant au sommet est alors égal à la composante perpendiculaire à l'élément de <img src="https://latex.codecogs.com/svg.latex? F_{x,sup} "/> soit 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V = F_{x,sup} \cdot sin(\alpha)= 8.15 \; kN "/>
<br/><br/>
Le moment au sommet est nul car il y a une rotule.

A mi travée, l'effort normal est 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? N = -F_{x,sup} \cdot cos(\alpha) - q_{neige,1,para} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} = -30.1 \; kN "/>
<br/><br/>
A mi travée, l'effort tranchant est 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V = F_{x,sup} \cdot sin(\alpha) - q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} = 0 \; kN "/>
<br/><br/>
A mi travée, le moment est 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M = -F_{x,sup} \cdot sin(\alpha) \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} + q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} \cdot \frac{1}{2} = -18.1 \; kNm "/>
<br/><br/>
A l'angle, l'effort normal est 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? N = -F_{x,sup} \cdot cos(\alpha) - q_{nege,1,para} \cdot \frac{17/2}{cos(\alpha)} = -32.5 \; kN "/>
<br/><br/>
A l'angle, l'effort tranchant est 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V = F_{x,sup} \cdot sin(\alpha) - q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)} = -8.15 \; kN "/>
<br/><br/>
A l'angle, le moment est 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M = -F_{x,sup} \cdot sin(\alpha) \frac{17/2}{cos(\alpha)} + q_{neige,1,perp} \cdot \frac{17/2}{cos(\alpha)}\cdot \frac{1}{2} = 0 \; kNm "/>

### Diagramme des moments
![I_Cadre avec…_Solutions_Fig 8](https://user-images.githubusercontent.com/92794615/181185137-8148a15c-d9ca-495a-87ad-47fed0b10eb6.jpg)

### Diagramme de l’effort tranchant
![I_Cadre avec…_Solutions_Fig 9](https://user-images.githubusercontent.com/92794615/181185169-df5463c8-3ec5-4366-b258-9324d64d279f.jpg)

### Diagramme de l’effort normal
![I_Cadre avec…_Solutions_Fig 10](https://user-images.githubusercontent.com/92794615/181185188-d7d4d1f6-a806-402d-b238-3e7871f09b59.jpg)

## Question 4

La force dans le tirant est relativement grande en comparaison des autres efforts dans la structure. Ce type de système devient avantageux lorsque l’on veut soulager les appuis de la structure en évitant ainsi de leur introduire une charge horizontale importante (le système isostatique est alors un cadre sur deux appuis fixes sans tirant). Pour donner un exemple, les murs en maçonnerie sont généralement très peu résistants dans leur axe transversal et ils ne peuvent généralement pas reprendre les efforts horizontaux engendrés par un système similaire sans tirant, c’est pourquoi dans le cas d’un bâtiment en briques avec un toit à deux pans il peut être préférable d’introduire un tirant tel que dans le système présenté.

## Question 5

* Nombre d’éléments: 3
* Nombre d’équations d’équilibre par élément (dans un plan): 3
* Nombre d’équations d’équilibre: <img src="https://latex.codecogs.com/svg.latex? N = 3 \cdot 3 = 9 "/>
* Nombre de réaction d’appuis: 4
* Nombre de réactions aux nœuds: 6
* Nombre d'inconnues statiques: <img src="https://latex.codecogs.com/svg.latex? U = 4 + 6 = 10 "/>
* Système à N équations pour U inconnues, <img src="https://latex.codecogs.com/svg.latex? U-N = 10-9=1 "/>, le système est hyperstatique de degré 1.

## Question 6

![I_Cadre avec…_Solutions_Fig 11](https://user-images.githubusercontent.com/92794615/181185235-c1ab06ff-558f-4653-bc78-9086e75216ef.jpg)

Pour calculer l’effort dans le tirant on isole le nœud ou s’applique la charge. 

* <img src="https://latex.codecogs.com/svg.latex? Q_{spots} = 100 \; kg = 1 \; kN "/>
* Angle entre le câble et l'horizontale: <img src="https://latex.codecogs.com/svg.latex? \beta = arctan \left(\frac{0.05}{17/2}\right) = 0.337^{\circ} "/>

La charge <img src="https://latex.codecogs.com/svg.latex? Q_{spots} "/> est reprise par les composantes verticales des forces de traction dans le câble. Le système étant symétrique nous pouvons en déduire que la force de traction à droite est égale à la force de traction à gauche dans le câble. Ainsi si T est la force de traction dans le câble, <img src="https://latex.codecogs.com/svg.latex? T_x "/> sa composante horizontale et <img src="https://latex.codecogs.com/svg.latex? T_y "/> sa composante verticale, nous avons:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \sum F_y = 0 = -2 \cdot T_y + Q_{spots} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? T_y = \frac{Q_{spots}}{2} = 0.5 \; kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? T = \frac{T_y}{sin(\beta)} = 85 \; kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? T_x = T \cdot cos(\beta) = 85 \; kN "/>

## Question 7

Le cas présenté dans cet exemple est un cas particulier de la statique. En effet les barres considérées dans la plupart des cas ont un comportement dit « linéaire ». Celles-ci peuvent en effet être soumises à des efforts en traction identiques aux efforts de compression ainsi qu’à des moments. Cependant les câbles sont des cas particuliers puisqu’ils ne peuvent pas reprendre d’efforts de compression ni de moments (ou alors négligeables). Il est dit qu’ils ont un comportement « non-linéaire ». Ainsi tant que les charges qui sont appliquées sur le cadre créent un effort de traction dans le câble, le calcul est « linéaire ». Si les charges appliquées sur le cadre engendrent une « compression » du câble, celui-ci ne pouvant pas reprendre cet effort on observe une déformation de la structure. Celle-ci peut se déformer jusqu’à effondrement ou rester en état d’équilibre intermédiaire mais pour vérifier cela il convient d’effectuer ce que l’on appelle un calcul « non-linéaire » qui est itératif.
Ainsi, l’exemple présenté est similaire à une nième étape du calcul itératif non-linéaire, la première étant un calcul avec un câble non déformé. 

![I_Cadre avec…_Solutions_Fig 12](https://user-images.githubusercontent.com/92794615/181185278-1f70481e-a2fd-4753-938c-5b61ccc6f2e3.jpg)

![I_Cadre avec…_Solutions_Fig 13](https://user-images.githubusercontent.com/92794615/181185297-b0e0f8a2-554e-4b4c-bd87-a6beb4a8c2c9.jpg)

Cela revient au même que de comprimer le câble depuis l’extérieur. La « non-linéarité » du câble va permettre des déformations très importantes. Nous pouvons d’ailleurs vérifier ce phénomène de la même manière que pour la question 1 ; le système devient en effet un mécanisme lorsque le câble est « comprimé » ($U-N= 5-6=-1$) et il est alors nécessaire que la structure soit appuyée sur deux appuis fixes pour être isostatique.

## Question 8

Le système expliqué à la question précédente montre que celui-ci est isostatique car l’on remplace le câble par des forces appliquées connues sur le cadre.

### Diagramme des moments
![I_Cadre avec…_Solutions_Fig 14](https://user-images.githubusercontent.com/92794615/181185317-b4f90322-38dc-487d-bde5-f0c5865bce87.jpg)

### Diagramme de l’effort tranchant
![I_Cadre avec…_Solutions_Fig 16](https://user-images.githubusercontent.com/92794615/181185608-a20dc4a8-44c7-4b46-978e-01c37588e702.jpg)

### Diagramme de l’effort normal 
![I_Cadre avec…_Solutions_Fig 15](https://user-images.githubusercontent.com/92794615/181185579-ce1de2f7-c52a-4aeb-b11b-b70ad1b565d8.jpg)

## Question 9

Si la déformation (flèche) tend à être nulle, ou si l’angle du câble tend à être nul, alors la force de traction dans le câble tend vers l’infini. La composante verticale de cette force tend alors vers zéro et la composante horizontale tend vers l’infini, ce qui est physiquement impossible.

## Question 10

Même avec une petite charge verticale appliquée au milieu d’un câble tendu entre deux points fixe, la tension engendrée dans le câble peut-être très grande. Il convient donc de faire très attention à ce genre de situation ou les efforts engendrés dans la structure peuvent être déterminants par la suite lors du dimensionnement.

Note : 
* Dans cette situation, en réalité le système va s’adapter (et peut être se rompre) par l’augmentation de la flèche du câble. Il faut effectuer un calcul itératif non-linéaire
* Cela explique pourquoi, souvent, ce genre de système contient des « suspentes » pour soutenir le câble ou tirant et retransmettre les charges verticalement et non horizontalement

![I_Cadre avec…_Solutions_Fig 17](https://user-images.githubusercontent.com/92794615/181185534-1cc6f4c7-a669-4129-8ff4-2212c7980aef.jpg)
