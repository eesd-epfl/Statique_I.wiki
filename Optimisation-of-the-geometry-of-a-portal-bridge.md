## Question 1

To check if the structure is isostatic, we first verify that it is not a mechanism. As this is not the case, we can dislocate the structure at the supports and hinges and externalise the reactions. We obtain the following:

![R_Optimisation of…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181264947-b424f24f-233c-4538-8709-93fc0522d3f8.jpg)

The number of unknowns is 9 and the number of equations <img src="https://latex.codecogs.com/svg.latex? 3\cdot 3=9 "/>. The structure is isostatic.

## Question 2

To determine the value of a, we express the moments for a uniformly distributed load $q$ at points A and B in function of a and solve the equation so they are equal.

The middle section can be seen as a simple beam. Therefore, the moment at mid-span is: 
<img src="https://latex.codecogs.com/svg.latex? M_A = \frac{q\cdot(20-2\cdot a)^2}{8} "/>

The moment at B is created by the reaction of the simple beam and the uniformly distributed load between B and the hinge:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_B = \frac{q\cdot(20-2\cdot a)}{2} \cdot a + \frac{q\cdot a^2}{2} "/>

We solve to find a when <img src="https://latex.codecogs.com/svg.latex? M_A=M_B "/> and find <img src="https://latex.codecogs.com/svg.latex? a=2.9 \;m "/>.

This optimisation is a good idea as it means we can keep the same dimensions for the longitudinal beams without it being oversized.

However, we should also verify that the reactions at the supports are never in traction as this poses construction and durability issues.

## Question 3

We draw the lines of influence by placing a simple cut which corresponds to the internal forces for which we want to draw the line at the point we want to check. We then introduce a displacement. Here, we do not really need to read values but only to understand where the loads should be placed so they are the most unfavourable.

We place the uniformly distributed loads where they are unfavourable and the concentrated loads near the maximum.

![R_Optimisation of…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181265007-f066cefb-de10-493a-956b-19e2244d310d.jpg)
