## Kirchenfeldbrücke

The static system we propose for this bridge is the following. The expansion joints on each concrete pier and at the abutments are modelled by sliding supports. If the arches where hinged at the base, there would be a narrowing of their width near it. As this is not the case, we can assume that the arches are fixed at their supports. Similarly, the props which connect the arches with the deck do not seem hinged either at the deck or at the arch.

![O_Static systems…_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/181263395-413bcc93-1969-414c-8511-0513b76c6ced.jpg)

This bridge is actually composed by several structures:
* The lateral spans which connect the abutments to the beginning of the arches (1). The number of unknowns is 5 and the number of equations 3, they are 2 times hyperstatic.
* The concrete piers which are isostatic cantilevers (2)
* The arches themselves (3). There are 8 unknowns and 3 equations so these are 5 times hyperstatic. Additionally, they are 12 times internally hyperstatic. Indeed, if the reactions forces are given to us, we would need to remove four props in order to be able to compute all the internal forces in the structure.
    
![O_Static systems…_Solutions_Fig 8](https://user-images.githubusercontent.com/92794615/181263423-13ac2517-3c4c-4eaf-8eba-69d9a194ddf4.jpg)   
    
## Pont de la Luette

If we look closely at the right-hand abutment, we can see that there is an expansion joint there. This bridge is called a "fixed bridge" as it is held at one abutment and free to move at the other. Additionally, there is a Gerber joint which is usually modelled by a hinge. In a concrete bridge, the piers are usually fixed at the top and at the bottom unless we can see a bearing.

![O_Static systems…_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/181263444-70187124-7ddc-4111-ab97-669d3e796b5d.jpg)

To determine the degree of hyperstaticity of this bridge, we dislocate the structure and count the number of unknows. Here we have 14 unknowns and 6 equations. The system is 8 times hyperstatic. Additionnally, it is 6 times hyperstatic internally. Indeed, if all the reactions are known, the internal forces inside of the struts cannot be computed using only the equilibrium equations.

![O_Static systems…_Solutions_Fig 9](https://user-images.githubusercontent.com/92794615/181263482-b427d459-352b-4d51-96e6-93b1661e4d65.jpg)

## Waldshut–Koblenz Rhine Bridge

This bridge is a continuous beam. We can assume that the bridge is held laterally only at one abutment.

![O_Static systems…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/181263508-b09781dc-1c32-4ccb-9615-4493ac00f446.jpg)

Instantly, we see that the bridge is two times hyperstatic.

## Pont Eric-Tabarly

We can see that the bridge is held laterally at the left-hand abutment and left free to expand at the right-hand one. The support of the deck at the level of the mast is usually a sliding support. The cables cannot withstand any other forces than traction so we can model them as bars (hinged at both extremities). The five cables at the left-end extremity of the bridge are called "retaining stays" as their function is to hold the tip of the mast. They are anchored directly in the abutment and do not support the deck.

![O_Static systems…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/181445351-03e7fbcf-1488-4ad2-8ca4-c9d074708432.jpg)

The structure is dislocated and the number of reactions counted. Here we simplified the system and considered the deck was directly connected to the mast without taking the cables into account. We obtain 25 unknowns and 6 equations, meaning that the bridge is 19 times hyperstatic.

![O_Static systems…_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/181263576-ebd69b3e-1fa6-4144-a2d7-132d424ca734.jpg)

## Mainbrü̈ucke Haßfurt

First we can consider that this bridge is only held laterally at one abutment. Then we see that it is a cantilever beam with two hinges in the middle span. We can easily show that this structure is isostatic.

![O_Static systems…_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/181263635-cc3f86f1-79ea-4288-b250-c34f1bfbd25f.jpg)

## Pont de la Dala

First, we can see that the bridge is held laterally at the left support and that there is an expansion joint at the right abutment. As the struts narrow down near their base, we can conclude that the supports at the base of the struts are hinged. However, the struts widen as they meet the deck so they are fixed there. We can count the number of reactions and find that the structure is 4 times hyperstatic.

![O_Static systems…_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/181263663-14ddff76-4194-422d-9a4f-ed7adf028853.jpg)
