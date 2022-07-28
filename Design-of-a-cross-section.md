## Question 1

The line of influence of the mid-span moment is obtained by placing a hinge at mid-span and introducing a unit rotation. In this case, we do not need the numerical values of the line of influence but only their shape to understand the functioning of the slabs and where to place the loads.

![Q_Design of…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181264668-cc2576e3-99b6-4460-8a7c-a6891e6499bb.jpg)

For the line of influence of the moment at the support, we place a hinge and introduce a unit rotation over the support.

![Q_Design of…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181264693-536c98b9-7087-455a-aa7b-4f16549c6c51.jpg)

For the line of influence of the shear force at the left-hand support, we introduce a unit displacement at the right-hand side of the support but keeping the lines parallel as differential rotation is not permitted.

![Q_Design of…_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/181264725-6c477c2d-fe6b-4cfb-974a-9f70be676c35.jpg)

## Question 2

When the slab is <img src="https://latex.codecogs.com/svg.latex? 25 \; cm "/> thick, its weight for a 1 meter deep slice is <img src="https://latex.codecogs.com/svg.latex? 0.25 \cdot 25 = 6.25 \; kN/m "/>. Similarly, when it becomes <img src="https://latex.codecogs.com/svg.latex? 45 \; cm "/> thick, it weights <img src="https://latex.codecogs.com/svg.latex? 0.45 \cdot 25 = 11.25 \; kN/m "/>. Therefore, the self-weight of the slab can be modelled with the following load. 

![Q_Design of…_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/181264758-40a032c4-39cc-49e0-ad1c-32c6a53a8b41.jpg)

To simplify the calculations, we can average this load over the length of the slab. The total load is:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? G = 6.25 \cdot (1.9+1.25 \cdot 2) + 11.25 \cdot (2 \cdot 0.5) + 4 \cdot 0.9 \cdot \frac{11.25+6.25}{2} = 70.25 \;kN "/><br/><br/>
Therefore, the average distributed load is:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? g = \frac{G}{L} = \frac{70.25}{9} = 7.8 \;kN/m "/>

## Question 3

To determine the most unfavourable placement of lanes, we follow these steps:
* We place only lanes where their load is unfavourable
* We always place the heavier lane (Lane 3) where it has the most important effect
* In general, the heaviest loads are the concentrated axle forces. When possible, one of the axle load should be placed at the maximum of the line of influence to have the most important effect. However, in the cases where the line of influence is symmetrical (e.g. for mid-span moment lines of influence), the same effect is achieved by placing the load symmetrically around the maximum.

The following determinant placement of loads were found (from left to right: mid-span moment, moment at the support, shear force).

![Q_Design of…_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/181264835-eb1a74ec-678b-47d5-862d-8a9b80d18040.jpg)

## Question 4

To calculate the design mid-span moment, the loads we place on the beam are: the averaged self-weight of <img src="https://latex.codecogs.com/svg.latex? 7.8 \;kN/m "/>, the asphalt load of <img src="https://latex.codecogs.com/svg.latex? 3 \;kN/m "/>, the distributed traffic loads <img src="https://latex.codecogs.com/svg.latex? 8.1 \;kN/m "/> and the two axle loads <img src="https://latex.codecogs.com/svg.latex? \frac{Q}{2} = 135\;kN "/>.

![Q_Design of…_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/181264866-3c9e732e-fa9e-4c60-8087-bbd24a194865.jpg)

We first calculate the reaction forces:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R=\frac{10.8\cdot 9 + 8.1 \cdot 3 + 135 \cdot 2}{2} = 196 \; kN "/><br/><br/>
We can then calculate the mid-span moment by making a section at mid-span and using equilibrium of one of the fragments:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M = -10.8 \cdot \frac{\left(2.4+0.6+3/2\right)^2}{2} + 196 \cdot \left(0.6 + 3/2\right)- 8.1 \cdot \frac{\left(3/2\right)^2}{2} - 135 \cdot 2/2 = 158 \; kNm "/><br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M = 158 \; kNm "/>

## Question 5

This type of model is very appropriate for distributed forces (both dead weight and distributed traffic loads). However, it is not entirely realistic when we model concentrated traffic loads. 

Here we make the assumption that the concentrated forces are distributed on the <img src="https://latex.codecogs.com/svg.latex? 1 \; m "/> thick slice of slab. In reality, they act on a square of <img src="https://latex.codecogs.com/svg.latex? 40\cdot 40 \;cm "/>. Therefore the behaviour of the slab is very different than for distributed loads. The concentrated loads will be supported in several directions and a diffusion of the moment will take place over the depth of the slab. 

Therefore, to take these loads into account, we need a 2D model of the slab which will give us the moments produced in the slab in all directions. However, the model we used can still be used for distributed loads and the effects can be summed afterwards for the design. 