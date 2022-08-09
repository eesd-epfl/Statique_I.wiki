The first step to determine if a structure is isostatic or hyperstatic is always to verify that the system is not a mechanism. If it is not the case, the structure should then be dislocated and the connection and reaction forces externalised. 

Then, the number of unknowns can be counted (making sure that we count one unknown for both an action and a reaction in the case of connection forces). The number of equation can then be determined by counting 3 for beam elements and 1 for bars. 

Bars are drawn with a lighter line to distinguish them from the beams. When a bar is connected to a hinged support, it can be reduced to a rolling support with its reaction in the direction of the bar.

## System 1

![E_Isostatic, hyperstatic…_Solutions_Fig 1](https://user-images.githubusercontent.com/92794615/183691674-e424123a-6109-4a97-b618-93e171748116.jpg)

* 7 unknowns
* $3+3+1 = 7$ equations
* The system is isostatic

## System 2

![E_Isostatic, hyperstatic…_Solutions_Fig 2](https://user-images.githubusercontent.com/92794615/183691725-d7f4605e-4453-411f-92fd-1afb70b7dd60.jpg)

* 8 unknowns
* $3+3+3+1 = 10$ equations
* The system is hyperstatic with degree $10-8=2$

## System 3

![E_Isostatic, hyperstatic…_Solutions_Fig 3](https://user-images.githubusercontent.com/92794615/183691792-b7472347-3440-4600-a92d-7b27d8b2afd1.jpg)

* 4 unknowns
* $3$ equations
* The system is hyperstatic with degree $4-3=1$

## System 4

![E_Isostatic, hyperstatic…_Solutions_Fig 4](https://user-images.githubusercontent.com/92794615/183691835-4f5aaa1f-dd56-44bc-9941-a0e79f8afe46.jpg)

* 11 unknowns
* $3+3+3+1+1=11$ equations
* The system is isostatic

## System 5

![E_Isostatic, hyperstatic…_Solutions_Fig 5](https://user-images.githubusercontent.com/92794615/183693771-32d11904-d9b2-4056-9edb-52bd910e4629.jpg)


* 3 unknowns
* $3$ equations
* The system is isostatic

## System 6

![E_Isostatic, hyperstatic…_Solutions_Fig 6](https://user-images.githubusercontent.com/92794615/183691953-eaa11329-ccdf-470f-980a-eb7ba41dc57a.jpg)

* 7 unknowns
* $3+3=6$ equations
* The system is hyperstatic with degree $7-6 = 1$

## System 7

![E_Isostatic, hyperstatic…_Solutions_Fig 7](https://user-images.githubusercontent.com/92794615/183691995-819482e4-a7a9-4866-8975-f380bab7b881.jpg)

* 6 unknowns
* $3+3=6$ equations
* The system is isostatic
\end{itemize}

## System 8

![E_Isostatic, hyperstatic…_Solutions_Fig 8](https://user-images.githubusercontent.com/92794615/183694290-df0eaaab-70e9-40a0-bbe2-a50f5b6c714f.jpg)

It is a mechanism. The placement of the bars do not prevent lateral displacement of the structure.

## System 9

![E_Isostatic, hyperstatic…_Solutions_Fig 10](https://user-images.githubusercontent.com/92794615/183692196-d668aa43-7fe0-47c0-ac83-954f7f37cc04.jpg)

* 9 unknowns
* $3+3+3=9$ equations
* The system is isostatic

## System 10

![E_Isostatic, hyperstatic…_Solutions_Fig 11](https://user-images.githubusercontent.com/92794615/183692243-51d1d032-f8ed-49f1-a726-f80d39761365.jpg)

* 4 unknowns
* $3$ equations
* The system is hyperstatic with degree $4-3=1$

## System 11

![E_Isostatic, hyperstatic…_Solutions_Fig 12](https://user-images.githubusercontent.com/92794615/183692351-88874336-9f56-4617-8c9e-ac95179619c6.jpg)

* 9 unknowns
* $3+3+3=9$ equations
* The system is isostatic

## System 12

![E_Isostatic, hyperstatic…_Solutions_Fig 13](https://user-images.githubusercontent.com/92794615/183692410-4cac0bc3-4507-4be5-ac3f-b41b34c76b87.jpg)

The system is a mechanism.

## System 13

![Scan_vincens_090820220988_004](https://user-images.githubusercontent.com/92794615/183692633-d183bdf4-9d71-4f94-b5d3-8fca1b6bdea9.jpg)

* 9 unknowns
* $3+3+3=9$ equations
* The system is isostatic

## System 14

![E_Isostatic, hyperstatic…_Solutions_Fig 15](https://user-images.githubusercontent.com/92794615/183692704-c7f2d980-7c88-4b29-834b-3a52d7116089.jpg)

* 12 unknowns
* $3+3+3+3=12$ equations
* The system is isostatic

## System 15

![E_Isostatic, hyperstatic…_Solutions_Fig 16](https://user-images.githubusercontent.com/92794615/183692756-2a9402b1-d161-4e2c-b398-bdd8a9128f40.jpg)

* 10 unknowns
* $3+3+3=9$ equations
* The system is hyperstatic with degree $10-9=1$

## System 16

![E_Isostatic, hyperstatic…_Solutions_Fig 17](https://user-images.githubusercontent.com/92794615/183692806-a3256035-2154-4981-824d-0cf293666052.jpg)

We first consider the truss beam on the right-hand side as a solid element. 
* 6 unknowns
* $3+3$ equations
* The system is isostatic externally

We check the internal isostaticity of the truss beam.
* Number of bars: 9 (1 unknown per bar)
* Numbers of hinges: 6 (2 equations per hinge)
* $2\cdot6 -9= 3$. As we need 3 external forces for the equilibrium of the solid, the truss beam is internally isostatic.

## System 17

![E_Isostatic, hyperstatic…_Solutions_Fig 18](https://user-images.githubusercontent.com/92794615/183692860-838acdb6-6871-4570-b421-41a55edb02c1.jpg)

* 10 unknowns
* $3+3+4(cable)=10$ equations
* The system is isostatic

## System 18

The system is clearly isostatic

## System 19

![E_Isostatic, hyperstatic…_Solutions_Fig 19](https://user-images.githubusercontent.com/92794615/183692924-81d3bfed-2cdc-4519-be58-f1f268b8eb64.jpg)

The system may be simplified to a system of beams. A mechanism is easily detectable.

## System 20

![E_Isostatic, hyperstatic…_Solutions_Fig 20](https://user-images.githubusercontent.com/92794615/183692972-03d9d713-8d8d-4586-89dc-7e44b8748b97.jpg)

A mechanism is easily detectable.

## System 21

![E_Isostatic, hyperstatic…_Solutions_Fig 21](https://user-images.githubusercontent.com/92794615/183693038-ab2fcc44-68c7-418d-a6c6-d7897349947f.jpg)

* 21 unknowns
* $3\cdot7=21$ equations
* The system is isostatic

## System 22

![E_Isostatic, hyperstatic…_Solutions_Fig 22](https://user-images.githubusercontent.com/92794615/183693078-11b00bf4-bb45-46ee-9e5c-d7fb7ffc1d26.jpg)

A mechanism is easily detectable.

## System 23

![E_Isostatic, hyperstatic…_Solutions_Fig 23](https://user-images.githubusercontent.com/92794615/183693130-68f946ad-cf55-4e93-b972-6d636014bec6.jpg)

* 3 unknowns
* $3$ equations
* The system is isostatic

## System 24

![E_Isostatic, hyperstatic…_Solutions_Fig 24](https://user-images.githubusercontent.com/92794615/183693201-58e52421-82ae-43ef-a091-8ec5394e87a4.jpg)

* 6 unknowns
* $3+3=6$ equations
* The system is isostatic

## System 25

![E_Isostatic, hyperstatic…_Solutions_Fig 25](https://user-images.githubusercontent.com/92794615/183694640-ecf15d3b-6776-4eed-bdf1-593c415ec719.jpg)

* 6 unknowns
* $6$ equations
* The system is isostatic

## System 26

![E_Isostatic, hyperstatic…_Solutions_Fig 26](https://user-images.githubusercontent.com/92794615/183693301-6aba56d4-d461-43c6-8c50-8a512a9978a9.jpg)

A mechanism is easily detectable.

## System 27

![E_Isostatic, hyperstatic…_Solutions_Fig 27](https://user-images.githubusercontent.com/92794615/183693332-7b26c941-bdc2-4b7d-8ad5-a09daf1b8125.jpg)

* 6 unknowns
* $3$ equations
* The system is hyperstatic with degree $6-3=3$

## System 28

![E_Isostatic, hyperstatic…_Solutions_Fig 28](https://user-images.githubusercontent.com/92794615/183693366-90d126d9-f81d-4397-b707-2165bed834e3.jpg)

* 12 unknowns
* $3+3+3+1=10$ equations
* The system is hyperstatic with degree $12-10=2$

## System 29

![E_Isostatic, hyperstatic…_Solutions_Fig 29](https://user-images.githubusercontent.com/92794615/183693407-37359cae-9cf2-4657-88b4-b79fbf521635.jpg)

* 5 unknowns
* $3$ equations
* The system is hyperstatic with degree $5-3=2$

## System 30

The system is clearly isostatic externally. Internally:

* Number of bars: 16 (1 unknown per bar)
* Numbers of hinges: 8 (2 equations per hinge)
* $2\cdot8 -16= 0$. As we need 3 external forces for the equilibrium of the solid, we miss 3 equations, the system is 3 times hyperstatic.

## System 31

The system is clearly three times hyperstatic internally and three times hyperstatic externally.

## System 32

The system is clearly two times hyperstatic.