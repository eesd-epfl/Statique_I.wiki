## Question 1

The forces applied as follows. We can sum up the hydraulic pressure on either side to simplify the calculations. Once this is done, the forces are reduced to concentrated loads and the reactions can be computed using equilibrium.

![T_Dimensionnement d’une…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181265351-d5e89346-814b-4186-b42b-f9ee6af07a7f.jpg)

Now using the differential equations for equilibrium, we know that:

* The N diagram will be triangular as the self-weight of the wall is uniformly distributed
* The V diagram will be triangular when the hydraulic pressure is constant and will follow a parabola when the pressure is triangular
* The M diagram will be a second order parabola when the shear force is triangular and a third order parabola when the shear force follows a second order parabola

![T_Dimensionnement d’une…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181265382-8fb62d42-3f19-4bc9-a4c4-5895225b21d8.jpg)

## Question 2

To determine the defining load case, it is always a good idea to trace the line of influence. To draw the line of influence of the maximum moment, we introduce a rotation at the base of the wall. We instantly see that the defining load case is when one of the reservoirs is full and the other empty. We choose to fill reservoir 1 so we have <img src="https://latex.codecogs.com/svg.latex? h_1 = 4 \;m "/> and <img src="https://latex.codecogs.com/svg.latex? h_2 = 0 \; m "/>.

![T_Dimensionnement d’une…_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/181265405-db1f7dfb-4069-44ce-8490-76c85d0a8e36.jpg)

The moment at the base of the wall for this load case is <img src="https://latex.codecogs.com/svg.latex? M=\frac{40 \cdot 4}{2} \cdot 4 \cdot \frac{1}{3} = 107 \; kNm "/>.

## Question 3

Using equilibrium of vertical forces, we know that <img src="https://latex.codecogs.com/svg.latex? F_y "/> is the total weight of the wall and the foundations. That is:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? F_y = (0.3 \cdot 4 + 0.3 \cdot b) \cdot 25 "/><br/><br/>

Similarly, we understand that <img src="https://latex.codecogs.com/svg.latex? F_x "/> is the shear force at the base of the wall. That is <img src="https://latex.codecogs.com/svg.latex? F_x = \frac{40 \cdot 4}{2} = 80 \;kN "/>

The moment created by <img src="https://latex.codecogs.com/svg.latex? F_x "/> and <img src="https://latex.codecogs.com/svg.latex? F_y "/> around the base of the wall should be equal to M in order to prevent the wall from rotating. That is to say:<br/><br/>
<img src="https://latex.codecogs.com/svg.latex? F_x \cdot \frac{b}{2} - F_y \cdot 0.15 = M "/><br/><br/>
or:
<img src="https://latex.codecogs.com/svg.latex? (0.3 \cdot 4 + 0.3 \cdot b) \cdot 25 - 80 \cdot 0.15 = 107 "/><br/><br/>
finally, we find:
<img src="https://latex.codecogs.com/svg.latex? b=4.0 \;m "/><br/><br/>
