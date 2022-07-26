## Question 1

As <img src="https://latex.codecogs.com/svg.latex? \frac{dM}{dx} = - V(x) "/>, we can compute the shear diagram by calculating the slope of the moment diagram on each continuous section. As a rule, if the moment diagram slopes downwards, V is negative and if it slopes upwards, V is positive.

For the sections where the moment diagram is linear, the slope is quickly computed using the values at the extremes. However, on the section where the moment diagram follows a second order parabola, we determine the expression of the moment and differentiate it to obtain the expression of the shear force. Other methods could also be used (property of the point of intersection of the tangents of a stretch of parabola).

We fix <img src="https://latex.codecogs.com/svg.latex? x=0 "/> at the level of the third support. The expression of the moment diagram is:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M(x) = a+b\cdot x + c\cdot x^2 "/>
<br/><br/>
As we know the values of M(x) at the third support, at the local maximum and at the fourth support, we can solve the following system:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M(0) = a = - \frac{q\cdot L^2}{8} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M(\frac{5 \cdot L}{8}) = a + b \cdot \frac{5 \cdot L}{8} + c \cdot \frac{25 \cdot L^2}{64} = \frac{9 \cdot q \cdot L^2}{128} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M(L) = a + b \cdot L + c \cdot L^2 = 0 "/>

We find: 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M(x) = -\frac{q \cdot L^2}{8} + \frac{5 \cdot q \cdot L}{8} \cdot x - \frac{q}{2} \cdot x^2 "/>

Therefore, 
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V(x) = -\frac{dM(x)}{dx} = -\frac{5 \cdot q \cdot L}{8} + q \cdot x "/>

We obtain the values at the extremities:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V(0) = -\frac{5}{8} \cdot q \cdot L "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? V(L) = \frac{3}{8} \cdot q \cdot L "/>

![E_1](https://user-images.githubusercontent.com/92794615/180958243-e25b89f4-a499-4280-9bff-4b23c9451385.jpg)


## Question 2

A concentrated load applied on a beam causes a leap in the shear diagram with amplitude equal to the value of the force. To determine the direction of the concentrated load, the easiest way is to draw a small section of the beam and to draw the shear forces on either side. Using equilibrium of vertical forces, we instantly know the direction of the external load. An example of this procedure is given for the reaction at the second support.

![E_2](https://user-images.githubusercontent.com/92794615/180958303-51b456c5-e2c8-41f9-9647-2d209b93bef4.jpg)

When the shear diagram is linear, its slope is the value of the distributed load as <img src="https://latex.codecogs.com/svg.latex? \frac{dV}{dx} = -q(x) "/>.

![E_3](https://user-images.githubusercontent.com/92794615/180958327-90baa43c-a3c2-44c2-9863-f5edf7d6c55f.jpg)

## Question 3

![E_4](https://user-images.githubusercontent.com/92794615/180958359-87ea14e3-2c19-4bbb-8acc-bd8a7137a587.jpg)

## Question 4

### Bending moment at point A

We begin by placing a hinge at point A and externalising the moment, obtaining the mechanism sketched below. The virtual rotation <img src="https://latex.codecogs.com/svg.latex? \delta\theta "/> at the first support is used to express the rotation of the hinge at point A and the displacement of the external forces.

![E_5](https://user-images.githubusercontent.com/92794615/180958394-9a4bfcc1-3028-4217-a65b-bb9f8f0e80ec.jpg)

Then we can calculate the internal and external virtual work:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \delta W_{int} = - M_A \cdot 2 \cdot \delta\theta "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \delta W_{ext} = \frac{q\cdot L}{2} \cdot \frac{\delta\theta \cdot L}{2} - \frac{q\cdot L}{2} \cdot \frac{\delta\theta \cdot L}{4} "/>
<br/><br/>

As <img src="https://latex.codecogs.com/svg.latex? \delta W_{int} + \delta W_{ext} = 0 "/>, we obtain:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_A = \frac{1}{2} \cdot \left(  \frac{q\cdot L}{2} \cdot \frac{L}{2} - \frac{q\cdot L}{2} \cdot \frac{L}{4}\right) = \frac{q\cdot L^2}{16} "/>

### Bending moment at point B

We place a hinge at point B and externalise the moment <img src="https://latex.codecogs.com/svg.latex? M_B "/>, obtaining the mechanism sketched below. The virtual rotation <img src="https://latex.codecogs.com/svg.latex? \delta\theta "/> at the fourth support is used to express the rotation of the hinge at point B and the displacement of the external forces. The distributed load is reduced to 2 concentrated loads on either side of the hinge.

![E_6](https://user-images.githubusercontent.com/92794615/180958430-d3ef1ab0-b89e-418d-b0c8-b0e70e55c0a1.jpg)
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \delta W_{int} = - M_B \cdot \left( \delta\theta + \frac{\delta\theta \cdot 3}{5} \right) = -M_B \cdot \frac{8\cdot \delta\theta}{5} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \delta W_{ext} = -\frac{q\cdot L}{2} \cdot \frac{\delta\theta \cdot 3}{5} \cdot \frac{L}{4} + \frac{5 \cdot q \cdot L}{8} \cdot \frac{\delta\theta \cdot 3}{5} \cdot \frac{5\cdot L}{16} + \cdot \frac{3 \cdot q \cdot L}{8} \cdot \delta\theta \cdot \frac{3 \cdot q \cdot L}{8} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? \delta W_{ext} = \delta\theta \cdot \frac{9 \cdot q \cdot L^2}{80} "/>

We obtain:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_B = \frac{5}{8} \cdot  \frac{9 \cdot q \cdot L^2}{80}= \frac{9 \cdot q\cdot L^2}{128} "/>
