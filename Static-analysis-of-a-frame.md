## Question 1

If we look closely at this structure, we can see that the beam and the two columns can be analysed separately with regards to the moment and the shear force. This means that we can solve the three parts independently. Additionally, we propose to use the principle of superposition and calculate separately the internal forces diagrams for the distributed loads and the concentrated loads, summing up the diagrams in the end. The normal force diagram is left for later as it can be obtained quickly without using the principle of superposition.

First for the beam we obtain the following diagrams:

![L_1](https://user-images.githubusercontent.com/92794615/181259340-887b9752-ec4c-4618-893c-bdb5a0775ea1.jpg)

![L_3](https://user-images.githubusercontent.com/92794615/181259377-42da9cfb-e39c-47d8-b6e5-7c45f71acd0b.jpg)

Then for the left-hand column:

![L_2](https://user-images.githubusercontent.com/92794615/181259409-744a1d6b-2283-4a5c-92ec-004889a9a0ba.jpg)

![L_4](https://user-images.githubusercontent.com/92794615/181259465-5e1af1c4-02a9-4e68-b304-4a0988b4173d.jpg)

For the right-hand beam:

![L_5](https://user-images.githubusercontent.com/92794615/181259506-cf443ee6-bf25-4be4-bc5f-d280f7c7ec2c.jpg)

![L_14](https://user-images.githubusercontent.com/92794615/181259542-1dd3ade3-0c8e-41b2-a633-811246e7a083.jpg)

Finally, we can sum up the bending moment and shear force diagrams. The normal force diagram is obtained by using the shear diagram. For each node — starting from the hinges and going down — we can use equilibrium of vertical forces. This gives us the normal force diagram in the columns. Using equilibrium of horizontal forces around the left-hand corner of the frame will give us the normal force inside the beam which is transmitted to the support at the right-hand corner of the frame.

![L_6](https://user-images.githubusercontent.com/92794615/181259570-f0ac9328-a454-4b3d-9d7d-d490169245a8.jpg)

![L_7](https://user-images.githubusercontent.com/92794615/181259578-15566241-d485-48d0-aced-cbac7ee130db.jpg)

![L_8](https://user-images.githubusercontent.com/92794615/181259594-8de38230-7169-4afa-aadf-8d4b8b14b253.jpg)

## Question 2

The deformed shape is obtained from the moment diagram. At the hinges, the right angle should not be conserved.

![L_12](https://user-images.githubusercontent.com/92794615/181259634-c9c03fb3-51de-48e1-bac9-4a52d00786dd.jpg)

## Question 3

If we remove the two hinges, we know that the frame will deform differently. We begin by drawing the deformed shape instinctively. The main difference is that the right angle will be conserved at the corners of the frame. This has an effect on the curvature and therefore on the moment diagram. We can consider that the shape of the moment diagram does not change but the values at the corners of the frame are not forced to 0. Using that, we can modify the moment diagram obtained previously and adapt it so it produces the deformed shape of the hyperstatic frame. 

![L_11](https://user-images.githubusercontent.com/92794615/181260227-0a635f5c-4373-44af-9c76-1b788f05e53b.jpg)

![L_10](https://user-images.githubusercontent.com/92794615/181259688-2b75182f-f138-47c2-9bca-9cc49e296269.jpg)

## Question 4

As we see in the deformed shape, the displacements both in the beam and in the column are smaller, the structure is working together rather than apart to transmit the bending moment which means that it becomes more rigid. Additionally, the effect of developing a negative moment at the corner of the frame is that the mid-span moment of the beam is reduced. This means that smaller cross-section dimensions or/and reinforcement for this beam can be chosen. In the columns however, the behaviour is not really improved. Overall, monolithic structures are preferred when using reinforced concrete as producing rigid corners is easier with this material than making hinges and the overall behaviour is much improved. 
