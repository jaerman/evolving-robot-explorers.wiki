##Goal of the mission

To discover **extra-terrestrial life** on a celestial body in the solar system.

### Assumptions

Finding ET life is a vague task. To tackle this problem we need to divide it in sub-problems and find the ground rules and restrictions in order to accomplish them.
- We reduce the problem of finding ET life to the problem of finding water and checking for life inside the water
- Europa high probability of containing water
- Water not on surface -> assumed to be beneath thick crust of ice
- Thickness estimates to be 100m < T < 30km
- Europa distance = 390mio km = 16 light minutes -> no direct remote control / no human mission
--> autonomous robots
- if anything we know something about the surface but little to nothing about things beneath it -> we need adapting robots which evolve to specific needs
- We consider start, transport and landing on a planet or moon as problems which are already solved by astronautics. 

**Mission** 
The mission can be subdivided into several parts. 

To accomplish the mission of finding water in differenten environments we need robots which can adapt to the environment on the exoplanet. Since little is known about the environment of the relevant exoplanets it's considered impossible to design a robot which can do the task. So we suggest co-evolving robots in three stages. The robot is autonomous.

### First stage - Simulation:
Evolving of morphology that can move and drill to sub surface oceans. Simulating earth-like environments instead of exoplanets or moons, refinement should be in stage 3. But maybe account for diffent gravities
* Where should the sensors be placed
* move on different surfaces, vertically inside cracks
* gradually improve the simulation environment to close the reality gap 

### Second stage:
* Build the evolved robot design and test it
* Input from the real robot can influence the next simulation

### Third stage:
* The completly working robot is send to an exoplanet
* Robot should adjust for the difference between earth and the exoplanet
* mainly evolve the controller in this stage


The **problem** we have to consider is how to reach the water. It might be under a crust of ice which could be thick up to several hunderts of kilometers. 

We have to decide how much morphology and behaviour will be predefined and how much can be changed by the robot. Therefore we decided to **simplify the problem** first and simulate it using Webots. Starting with a few building blocks, the robot should evolve on a landscape with ice. The cost function could be to get as deep as possible and to check whether there is water (as a reward).  

The **pre-evolved robot** will then be send to the planet to be finally adapted to the environment there. In this way it already has developed some skills, i.e. to drill through ice. 

The system which will be build should consist a **basis station** to enable the evaluation of samples gathered during the expedition. 