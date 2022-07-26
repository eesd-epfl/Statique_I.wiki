

<img src="https://latex.codecogs.com/svg.latex? xxx "/>

## Question 1

First, the lateral distributed load exerted by the liquids should be computed. These loads are triangular with slope <img src="https://latex.codecogs.com/svg.latex? \gamma_. \cdot g "/>. We perform the calculation on an assumed 1 m long representative segment. The maximum values (at the bottom of the tank) are:
* left: <img src="https://latex.codecogs.com/svg.latex? q_{1, max} = \gamma_1 \cdot g \cdot h_1 = 1.0 \cdot 10^3 \cdot 10 \cdot 1.0 = 10.0 \; kN/m "/>
* right: <img src="https://latex.codecogs.com/svg.latex? q_{2, max} = \gamma_2 \cdot g \cdot h_2 = 0.9 \cdot 10^3 \cdot 10 \cdot 0.8 = 7.2 \; kN/m "/>

![F_1](https://user-images.githubusercontent.com/92794615/180958528-d21e5e1b-acd4-4ef7-836b-1dd73c157855.jpg)

As we only focus on the trap door, we can cut around it and calculate the extremity values.

![F_2](https://user-images.githubusercontent.com/92794615/180958572-aa2ee1b7-75d8-4039-97c5-8a0e9e0f07c6.jpg)

## Question 2

The first step is to replace the distributed loads by equivalent concentrated loads. It is easier to separate the distributed load into a uniform load and a triangular load using the principle of superposition as the position of the concentrated loads can be found more quick this way than calculating based on a trapesoid.

![F_3](https://user-images.githubusercontent.com/92794615/180958595-6da13b82-f4a6-4687-87e4-876ffa9a3a42.jpg)

Using equilibrium around the $x$ axis, we see that the resultant will have values: <img src="https://latex.codecogs.com/svg.latex? 2.1 + 0.5 - 1.4 - 0.4 = 0.8 \; kN "/>. Now, to determine the position z of the resultant, we use the fact that the moment created by the group of force at the foot of the trap door should be the same as the one created by the resultant.

![F_4](https://user-images.githubusercontent.com/92794615/180958628-79d5c6b5-2047-4e21-8172-29d95570886e.jpg)

<img src="https://latex.codecogs.com/svg.latex? 0.5 \cdot 0.1 - 0.4 \cdot 0.1 + 2.1 \cdot 0.15 - 1.4 \cdot 0.15 = R \cdot z "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? z = 0.14 \; m "/>

## Question 3

The static system of the trap door with the resulting external load is as follow.

![F_5](https://user-images.githubusercontent.com/92794615/180958674-7d1d89da-a7aa-4d80-a4ed-2bcee81ba209.jpg)

The moment at point A is: <img src="https://latex.codecogs.com/svg.latex? M_A = R \cdot (0.3 - 0.14) = 0.13 \; kNm "/>
