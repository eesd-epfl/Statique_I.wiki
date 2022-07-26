<img src="https://latex.codecogs.com/svg.latex? xxx "/>

## Question 1

We name the reaction forces for the left support <img src="https://latex.codecogs.com/svg.latex? R_{l,x} "/>, <img src="https://latex.codecogs.com/svg.latex? R_{l,y} "/> and <img src="https://latex.codecogs.com/svg.latex? M_{l} "/> and for the right support <img src="https://latex.codecogs.com/svg.latex? R_{r,x} "/> and <img src="https://latex.codecogs.com/svg.latex? R_{r,y} "/>. The connection forces at the hinge for frame 3 are <img src="https://latex.codecogs.com/svg.latex? R_{h,x} "/> and <img src="https://latex.codecogs.com/svg.latex? R_{h,y} "/>. In the calculations, we assume that all the forces are in the positive direction of the x and y axis. However, they are drawn in their actual direction in the figures.

### Frame 1

First, we calculate the moment <img src="https://latex.codecogs.com/svg.latex? M_{l} "/> using equilibrium of moments around the fixed end.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_{l} - F \cdot \frac{L}{2} - F \cdot \frac{L}{2} = 0 "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? M_{l} = - F \cdot L "/>

Then, using equilibrium of forces along both axes, we can calculate the other reactions.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l,x} = -F "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l,y} = F "/>

![D_1](https://user-images.githubusercontent.com/92794615/180957788-ecc1dea0-e85b-428b-a505-9e8a1421e19b.jpg)

### Frame 2

Using equilibrium of moments around the left support, we can first calculate the reaction at the right support.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{r,y} \cdot L - F \cdot \frac{L}{2} - F \cdot \frac{L}{2} = 0 "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{r,y} = F "/>

Then, using equilibrium of vertical forces, we obtain:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l,y} + R_{r,y} - F = 0 "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l,y} = 0 "/>

Finally, using equilibrium of horizontal forces:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l_x} = - F "/>

![D_2](https://user-images.githubusercontent.com/92794615/180957829-2b8878fd-0173-4d45-b0ad-4489abaef0d0.jpg)

### Frame 3

In this case, we need to explicitly solve a system of equations. The first step is to dislocate the structure at the hinge so that the connection forces appear. We obtain 2 systems: <img src="https://latex.codecogs.com/svg.latex? \Omega_1 "/> and <img src="https://latex.codecogs.com/svg.latex? \Omega_2 "/>.

![D_3](https://user-images.githubusercontent.com/92794615/180957874-d137f995-441f-4120-addc-9a83b75751a3.jpg)

First, we express <img src="https://latex.codecogs.com/svg.latex? R_{h,x} "/> in function of <img src="https://latex.codecogs.com/svg.latex? R_{h,y} "/> using equilibrium of moments at the right support on system <img src="https://latex.codecogs.com/svg.latex? \Omega_2 "/>.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{h,x} \cdot \frac{L}{2} + R_{h,y} \cdot \frac{L}{2} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{h,x} = - \frac{R_{h,y}}{2} "/>

Then using equilibrium of forces along both axes on system <img src="https://latex.codecogs.com/svg.latex? \Omega_2 "/>, we also express the reaction forces at the right support in function of <img src="https://latex.codecogs.com/svg.latex? R_{h,y} "/>.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{r,x} = R{h,x} = - \frac{R_{h,y}}{2} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{r,y} = R_{h,y} "/>

Then, using equilibrium of moments around the left support, we can calculate the value of <img src="https://latex.codecogs.com/svg.latex? R_{h,y} "/> and deduce <img src="https://latex.codecogs.com/svg.latex? R_{h,x} "/>.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? -F\cdot \frac{L}{2} - F \cdot \frac{L}{2} - R_{h,x} \cdot L + R_{h,y} \cdot \frac{L}{2} = 0 "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{h,y} = F "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{h,x} = -\frac{F}{2} "/>

Then, using equilibrium of forces along both axes on system <img src="https://latex.codecogs.com/svg.latex? \Omega_1 "/>, we calculate the reaction forces at the left support.
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l,x} = - F - R_{h,x} = -\frac{F}{2} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{l,y} = F - R{h,y} = 0 "/>

Finally, the reactions at the right support are:
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{r,x} = -\frac{F}{2} "/>
<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? R_{r,y} = F "/>

![D_4](https://user-images.githubusercontent.com/92794615/180957931-e16f9743-bf6f-4e74-aa55-1de7ec84a28a.jpg)

## Question 2

As there are only concentrated forces acting on the frame, the moment diagram is linear. We also know that at the supports, the moment is 0 and that the maximums and minimums will be either at the angles of the frame or at the position of concentrated loads. 

The maximum and minimum values are simply calculated by cutting the frame at the key areas and calculating the moment generated by the reaction forces and external loads at this point.

![D_5](https://user-images.githubusercontent.com/92794615/180957968-6c3d1f31-9ecb-455c-88ec-7cf99287606d.jpg)

## Question 3

The curvature of the deformed shape is derived from the moment diagram. When the moment is 0, the frame keeps its original shape. The right angles at the corners of the frame are preserved.

![D_6](https://user-images.githubusercontent.com/92794615/180957996-86f0006c-1032-43c4-90eb-16248c225a48.jpg)

## Question 4

Observing the moment diagram and the displaced shape, we instantly see that the third frame is more efficient as the internal forces are lower than for the 2 remaining frames. 

The displaced shape shows that displacements are kept low as opposed to the first frame which bends down significantly and the second one which undergoes significant lateral displacements.

This type of frames is commonly used today in timber construction for large spaces like gymnasiums. It is quite an efficient shape and the frame can be transported in 2 pieces to the construction site which is convenient. The behaviour of the frame is rendered more efficient if the cross beam has a double slope. 


![D_7](https://user-images.githubusercontent.com/92794615/180958014-0b9d125b-3ec0-4e8a-831a-0a935579705b.jpg)