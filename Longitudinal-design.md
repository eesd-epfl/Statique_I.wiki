## Question 1

To draw the line of influence of the moment at point A, we introduce a hinge at point A and apply a unit rotation to it. In this case, the value we can read at a given point is the moment created at A by a unit load located at this point. 

The direction in which we draw the line is not too important because we can always find the sign of the moment instinctively after reading the value if needed. In many cases, only the shape of the line of influence is necessary and not its values.

![P_Longitudinal design_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181263789-9828d0a8-0f56-44e7-a074-9dff94a64a7d.jpg)

To draw the line of influence of the moment at point B, we do the same as previously.

![P_Longitudinal design_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181264548-71cc074a-4394-4ec3-9ec8-03ad02f20312.jpg)

## Question 2

The defining load model is the one which creates the most important moment at A or B. Using the lines of influence, we can place both load models where they seem most unfavourable separately. We choose their placement by making sure the most important loads are where the moment they create (given by the line of influence) is the most important.

To compare the two models, we need to calculate their effect separately. This is done by multiplying the value of each load by its effect which can be read on the line of influence (it is the same procedure as when we compute the virtual work of a load when we use the Theorem of virtual displacements).

### Moment at point A
At point A, we can introduce model 1 this way to obtain the maximum effect. The most important loads are the concentrated forces so they are placed around the maximum of the line of influence. To the right, the line of influence changes sign so no load should be applied there as they would have a favourable effect on the moment at point A.

![P_Longitudinal design_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/181264126-36711f02-e00a-4057-b2b3-6e270da3602e.jpg)

We know that the rotation at point A of the line of influence is 1 so the rotation at each support is <img src="https://latex.codecogs.com/svg.latex? \theta = 0.5"/>.

Therefore:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_{A,1} = 2 \cdot 80 \cdot 10 \cdot \theta \cdot \frac{10}{2} + 2 \cdot 2 \cdot 250 \cdot \theta \cdot (10+1.6) = 9800 \;kNm "/><br/><br/>

Similarly, we introduce the loads of model 2 in the most unfavourable manner and compute the moment at point A they create.

![P_Longitudinal design_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/181264188-5ed6cabe-33ac-4f24-aa16-fb8af81d4603.jpg)

<img src="https://latex.codecogs.com/svg.latex? M_{A,2} = 133 \cdot 6.2 \cdot \theta \cdot \frac{6.2}{2} + 133 \cdot 1.75 \cdot \theta \cdot \left(6.2+5.3+\frac{1.75}{2}\right) + 133 \cdot 13.25 \cdot \theta \cdot \frac{13.25}{2} "/><br/><br/>
Finally,<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_{A,2}= 8556 \; kNm "/><br/><br/>

The first model is determinant in this case and should be used to design the bars of the lateral spans.

### Moment at point B

At point B, we can introduce model 1 this way to obtain the maximum effect. In this case, the rotation at point B is <img src="https://latex.codecogs.com/svg.latex? \theta_1 = 1 "/> so the rotation at the second hinge is <img src="https://latex.codecogs.com/svg.latex? \theta_2 = \frac{\theta_1 \cdot 8.5}{25.7}= 0.33 "/>.

![P_Longitudinal design_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/181264286-5741aa35-58af-4367-8490-d308f686e016.jpg)

<img src="https://latex.codecogs.com/svg.latex? M_{B,1} = 80 \cdot 5.3 \cdot \theta_1 \cdot \frac{5.3}{2} + 2 \cdot 250 \cdot \theta_1 \cdot (5.3+1.6) + 2 \cdot 250 \cdot \theta_2 \cdot (22.5 + 1.6) + 80 \cdot 22.5 \cdot \theta_2 \cdot \frac{22.5}{2} "/><br/><br/>
Finally,<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_{B,1} = 15233 \;kNm "/><br/><br/>

The second model is introduced this way.

![P_Longitudinal design_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/181264334-cfbe6781-2c12-4e90-9312-896bcb2ecf98.jpg)

<img src="https://latex.codecogs.com/svg.latex? M_{B,2} = 133 \cdot 8.5 \cdot \theta_1 \cdot \frac{8.5}{2} + 133 \cdot 6.5 \cdot \theta_2 \cdot \left(13.9+5.3+\frac{6.5}{2}\right) + 13.9 \cdot 133 \cdot \theta_2 \cdot \frac{13.9}{2} "/><br/><br/>
Finally,<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_{B,2}= 15449 \; kNm "/><br/><br/>

The second model is determinant in this case so it should be used to design the bars which are directly above the struts.

## Question 3

To calculate the moments in bars 1 and 2, there is no need to take in consideration the geometry of the truss. 

For a uniformly loaded beam, we know that the moment is maximum at mid-span. Additionally, we know that a moment M is a pair of forces $F$ with equal value <img src="https://latex.codecogs.com/svg.latex? F = \frac{M}{z} "/> but with inverse directions. z is the level arm or distance between the two forces.

In this case, the loads are equivalent to a uniformly distributed load <img src="https://latex.codecogs.com/svg.latex? q = \frac{6 \cdot 400}{25.7} = 93.3 \; kN/m "/>. 

The mid-span moment is <img src="https://latex.codecogs.com/svg.latex? M = \frac{q\cdot L^2}{8} = \frac{93.3 \cdot 25.7^2}{8} = 7703 \; kNm "/>. 

Then, the normal force in members 1 and 2 is the same and its value is <img src="https://latex.codecogs.com/svg.latex? \frac{M}{z} = \frac{7703}{4.3} = 1791 \;kN "/>. 

We can find instinctively the direction of the forces: as the beam will deflect downwards, bar 2 will be in traction and bar 1 in compression.

## Question 4

Graphic statics is a very powerful and quick way to calculate forces inside of a truss because it is based on drawing rather than on trigonometry and solving equations. It can be done on a piece paper with a satisfactory precision but also on a CAD software to obtain exact values. 

Here we only need to calculate of few internal forces. We begin by calculating the reaction at the left support: <img src="https://latex.codecogs.com/svg.latex? R=\frac{6 \cdot 400}{2} = 1200 \; kN "/>. Then, we can make a section through bars 3, 4 and 5 and draw the resulting left-hand part of the truss on a piece of paper. Then, we first solve the node at the left support, secondly the bottom node to the right of the left support and finally the top node.

The normal forces are approximately: <img src="https://latex.codecogs.com/svg.latex? N_3 = 2100\;kN "/>, <img src="https://latex.codecogs.com/svg.latex? N_4 = 100 \;kN "/> and <img src="https://latex.codecogs.com/svg.latex? N_5 = 1997 \;kN "/>.

![P_Longitudinal design_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/181264378-66e507eb-69ac-4e23-96b4-92e7f9bff23e.jpg)