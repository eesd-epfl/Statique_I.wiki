## Question 1
For a cantilever beam, we know the following:
* at the fixed end, the moment is maximum
* at the free end, the moment is 0
* if the load is uniformly distributed, the moment diagram follows a second order parabola
* instinctively, we know that the beam will bend downwards so the diagram should be drawn upwards of the beam
* if we replace the distributed load by an equivalent concentrated load $q\cdot L$, we can calculate the maximum moment: <img src="https://latex.codecogs.com/svg.latex?M_{max} = q \cdot L \cdot \frac{L}{2} = 25 \; kNm"/>
* if the load is uniformly distributed, the shear diagram will be linear
* knowing that <img src="https://latex.codecogs.com/svg.latex?\frac{dM}{dx} = -V(x)"/>, it implies that if the moment diagram has a negative slope, the shear force is negative
* the maximum value of the shear diagram is <img src="https://latex.codecogs.com/svg.latex?V_{max} = q \cdot L = 10 \; kN"/>

![B_Internal force…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/178019296-504e082f-55b8-4db6-8880-d5e289cf2299.jpg)


## Question 2

First, we compute the reaction forces:
* the equivalent concentrated force is <img src="https://latex.codecogs.com/svg.latex?\frac{q \cdot L}{2} = 5 \; kN"/>
* it is located at a distance <img src="https://latex.codecogs.com/svg.latex?\frac{1}{3} \cdot L = 1.7 \; m"/> from the left support
* using equilibrium, we find the following reactions:
![B_Internal force…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/178019308-b7d0fb58-775b-48c4-9874-6480bf2c9c42.jpg)


When a beam is subjected to distributed loads, it is good practice to first draw the shear diagram as it tells us where the maximum moment will be.
* as the distributed load is triangular, the shear diagram is a second order parabola
* as <img src="https://latex.codecogs.com/svg.latex?\frac{dV}{dx}= -q"/>, the slope of the shear diagram is maximum at the left support and 0 at the right support.
* we need to solve the following equation to determine where the shear force is 0:
    
![B_Internal force…_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/178019320-4f84de2c-e3a3-4457-8a94-2f25c3c0facd.jpg)

<img src="https://latex.codecogs.com/svg.latex?R_{left} - \frac{q+(q-0.4 \cdot x)}{2} \cdot x=0"/>
    
we obtain <img src="https://latex.codecogs.com/svg.latex?x=2.1 \; m"/>

Then, we can draw the bending moment diagram.

* it will follow a third order parabola
* the moment is 0 at extremities
* the maximum is obtained when <img src="https://latex.codecogs.com/svg.latex?V=0"/>, which is at <img src="https://latex.codecogs.com/svg.latex?x=2.1 \; m"/>
* we can calculate: 
    <img src="https://latex.codecogs.com/svg.latex?M_{max} = R_{left} \cdot 2.1 - \frac{(q-0.4 \cdot 2.1) \cdot 2.1^2}{2} - \frac{0.4 \cdot 2.1^2}{2} \cdot \frac{2\cdot 2.1}{3} = 3.1 \; kNm"/>

![B_Internal force…_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/178019334-434fb009-d14e-4874-a2e5-473f0559030c.jpg)

## Question 3

For this kind of situations, the easiest is to use the principle of superposition. We begin by treating the case where the beam is only subjected to the concentrated load.

* First, we calculate the reactions using equilibrium:
   
![B_Internal force…_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/178019351-be8200ad-dc97-493c-b862-47093021d4f3.jpg)

* then the shear and moment diagrams are easily computed:
    
![B_Internal force…_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/178019362-43ec43a4-e781-4107-8836-af0158fcf80f.jpg)

Then we can treat the case where the beam is only subjected to the distributed load.

* the reactions are easily computed
     
![B_Internal force…_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/178019385-f4b000b0-966b-4317-aa9e-450f781e0ace.jpg)
    
* the shear and bending moment diagrams are also easily computed
   
![B_Internal force…_Solutions_Fig 8](https://user-images.githubusercontent.com/92794615/178019397-ed19f886-57fe-4019-9fdc-18df9f8bd99c.jpg)

Finally, we can sum up the diagrams.

* to find where the maximum of the moment diagram will be, we have to find where the shear force is 0. Using the shear diagram, we easily find it is <img src="https://latex.codecogs.com/svg.latex?1.8 \; m"/> away from the right support.

![B_Internal force…_Solutions_Fig 9](https://user-images.githubusercontent.com/92794615/178019453-b942ef13-51d8-486f-9192-f43588ad5f3a.jpg)
    
## Question 4

First, we use a simple equilibrium of moment to calculate the reaction forces.

One way of looking at it is simply to see that the moment created by <img src="https://latex.codecogs.com/svg.latex?F"/> is <img src="https://latex.codecogs.com/svg.latex?M = F \cdot 1 = 1 \;kNm"/> and it has to be balanced by two vertical forces at the supports which are <img src="https://latex.codecogs.com/svg.latex?5 \; m"/> apart. These forces are of opposite direction and have a value <img src="https://latex.codecogs.com/svg.latex?R = \frac{M}{5} = 2 \; kN"/>. Their direction at each support is found instinctively by feeling how the system wants to move. In this case, the right support wants to go downwards and the left one upwards. The horizontal forces can only be supported by the left support as the other one is sliding.

![B_Internal force…_Solutions_Fig 10](https://user-images.githubusercontent.com/92794615/178019488-24009d91-02b5-455e-a6b2-d6a1cb3e79b0.jpg)

When there are only concentrated loads on the system, it is usually a good idea to start by drawing the moment diagram and then to use it to draw the shear diagram. If the moment diagram slopes downwards, the shear force is negative, else it is positive.

![B_Internal force…_Solutions_Fig 11](https://user-images.githubusercontent.com/92794615/178019513-a02f984a-b3ca-495d-9b73-8fe68f6728f6.jpg)
