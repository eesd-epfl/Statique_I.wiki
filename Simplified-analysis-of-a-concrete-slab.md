## Question 1

First, we calculate the reactions of the beam using equilibrium of moments. Second, we calculate the shear diagram which gives us the point where the moment is maximum in the 5 m span. Third, we can draw the moment diagram. All the exterior and internal forces are usually expressed per meter of slab. This means that distributed loads are in <img src="https://latex.codecogs.com/svg.latex?kN/m^2" />, shear force in kN/m and moments in kNm/m. In this case, the strip is already 1 m wide so there is no difference between expressing them per meter or not.

![M_1](https://user-images.githubusercontent.com/92794615/181260818-e8ecbfab-ebd9-4f6b-8682-5679b7495959.jpg)

## Question 2

Strips 1 have different width but we express the exterior and internal forces per meter of slab. 

![M_2](https://user-images.githubusercontent.com/92794615/181260852-c326cf32-9da4-44c7-814d-42430ed8a2cf.jpg)

## Question 3

The reactions of Strips 1 which are applied to Strips 2 need to be distributed on the leaning surface. As they were expressed in kN/m, we only need to divide them by the width of Strips 2 so in turn, the reactions and internal forces of Strips 2 are expressed per meter of slab. As in this case, the width is 1 m, this is instantaneous.

Similarly to question 1, we calculate the internal forces and reactions.

![M_3](https://user-images.githubusercontent.com/92794615/181260896-8d5300ec-a895-44c8-97a1-c464b5a2592d.jpg)

We can see how this model produces both the larger moments in the slab and larger reactions on the wall. It means this effect of force redistribution around openings needs to be taken into account. However, this model is conservative as the real behaviour is more complex. For instance, we could have chosen to widen Strips 1 which would reduce both moment and reactions. We also could make Strips 1 hyperstatic by supporting it on more strips which also would be favourable. To model a more realistic behaviour of the slab, we need a finite element analysis.
