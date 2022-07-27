## Question 1

![K_Sporthalle Buchholz_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181195714-2bb27137-dfc3-480d-8a51-e8875a5b574b.jpg)

## Question 2

* Nombre d'éléments: 3
* Nombre d'équations d'équilibre par élément (dans un plan): 3
* Nombre d'équations d'équilibre <img src="https://latex.codecogs.com/svg.latex? N = 3 \cdot 3 = 9 "/>
* Nombre de réaction d'appuis: 6
* Nombre de réactions aux nœuds: 4
* Nombre d'inconnues statiques <img src="https://latex.codecogs.com/svg.latex? U = 6 + 4 = 10 "/>
* Système à N équations pour U inconnues <img src="https://latex.codecogs.com/svg.latex? U - N = 10 - 9 = 1 "/> système
hyperstatique de degré 1

## Question 3

Cette donnée supplémentaire élimine une inconnue dans le système
d'équations d'équilibre. Le nombre d'inconnues de réaction d'appuis
passe alors de 6 à 5. Ainsi le nombre d'équations d'équilibre est égal
au nombre d'inconnues et le système peut alors être résolu de la même
manière qu'un système isostatique.

## Question 4

Nous avons donc:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V_{B} = 41.35\ kN "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? H_{A} = 0\ kN "/>


Pour résoudre le problème, Il faut séparer le système en 3
sous-systèmes, en effectuant une coupe en D et en F et en extériorisant
les forces au droit de ces rotules. Nous obtenons alors 9 équations
d'équilibre pour 8 inconnues (2 réactions verticales, 2 horizontales, 2
forces en D et 2 en F).

### Diagramme des moments
![K_Sporthalle Buchholz_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181195759-38faeb61-988f-46fb-b7be-c7bb40da2068.jpg)

### Diagramme de l’effort tranchant
![K_Sporthalle Buchholz_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/181195773-f4d9ca44-74bb-4b75-aaf7-0bb57507d16e.jpg)

### Diagramme de l’effort normal
![K_Sporthalle Buchholz_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/181195789-07f1b068-129c-410d-95e9-eabe8b39dd4f.jpg)

### Réactions d’appuis
![K_Sporthalle Buchholz_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/181195800-fcb2fea0-004b-43d7-aee4-87080f064c32.jpg)

## Question 5

Nous avons donc la répartition de charge de neige suivante,

### Question 1
![K_Sporthalle Buchholz_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/181195868-e3b9a692-e623-4b26-b414-eb1e82ce120b.jpg)

Nous savons que
<img src="https://latex.codecogs.com/svg.latex? V_{A} = 4.37\ kN "/>
<img src="https://latex.codecogs.com/svg.latex? V_{B} = 30.41\ kN "/>
<img src="https://latex.codecogs.com/svg.latex? V_{C} = 26.72\ kN "/>

et de l'exercice précédent,
<img src="https://latex.codecogs.com/svg.latex? H_{A} = 0\ kN "/>

### Diagramme des moments
![K_Sporthalle Buchholz_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/181195907-f2339e4e-cfee-4059-be5d-34449ba2467a.jpg)

### Diagramme de l’effort tranchant
![K_Sporthalle Buchholz_Solutions_Fig 8](https://user-images.githubusercontent.com/92794615/181195925-25eea623-9695-4741-abc0-242c63a481f4.jpg)

### Diagramme de l’effort normal
![K_Sporthalle Buchholz_Solutions_Fig 9](https://user-images.githubusercontent.com/92794615/181195955-4639789d-69f1-4d0d-b819-a437b0875055.jpg)

### Réactions d’appuis
![K_Sporthalle Buchholz_Solutions_Fig 10](https://user-images.githubusercontent.com/92794615/181195964-32533ff7-2317-4fe5-a96f-938c64cc5b8d.jpg)

## Question 6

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

## Question 7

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

## Question 8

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

### Modèle à inerties variables
![K_Sporthalle Buchholz_Solutions_Fig 21](https://user-images.githubusercontent.com/92794615/181196017-b00cf3a5-9c6b-49d1-95d4-966bbd0683f8.jpg)

### Diagramme des moments
![K_Sporthalle Buchholz_Solutions_Fig 22](https://user-images.githubusercontent.com/92794615/181196034-08e3b154-2095-4262-abd9-0cdd620b01f5.jpg)

### Diagramme de l’effort tranchant
![K_Sporthalle Buchholz_Solutions_Fig 23](https://user-images.githubusercontent.com/92794615/181196056-a6492320-2d7f-4ca7-8a44-b16b5e448984.jpg)

### Diagramme de l’effort normal
![K_Sporthalle Buchholz_Solutions_Fig 24](https://user-images.githubusercontent.com/92794615/181196077-70f5456f-ea46-4c7d-b534-2e4af76f3a92.jpg)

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