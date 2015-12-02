##Goal of the mission

To discover **extra-terrestrial life** on a celestial body in the solar system.

### Assumptions

Finding ET life is a vague task. To tackle this problem we need to divide it in sub-problems and find the ground rules and restrictions in order to accomplish them.
- We reduce the problem of finding ET life to the problem of finding water and checking for life inside the water
- We consider start, transport and landing on a celestial body as problems which are already solved by astronautics. 
- Very little is known about the celestial bodies assumed to have water. This makes pre planning near impossible. So robots which explore those celestial bodies need to adapt on sight.
- Jupiter moon, Europa has a high probability of containing water and is relativly close to the earth. So we focus on finding water on Europa first.
- On Europa (and other celestial bodies) the Water is not on the surface. The water is assumed to be beneath athick crust of ice. The Thickness estimates range from 100m to 30km
- Due to the distance from earth to Europa(390.000.000 km) we assume that sending humans or having a remote control of robots is not feasible.

### Proposed Solution
To reach water under kilometers of ice we need to somehow get trough it. Since standart methods for drilling in ice are not possible on europa we need to come up with a different solution. For example the deepest hole drilled on earth is 12,26 Kilometer deep. So drilling 30km is unprecedented. We don't know better methods that would work (see https://github.com/jaerman/evolving-robot-explorers/wiki/Discarded-Ideas) 

The **problem** we have to consider is how to reach the water. It might be under a crust of ice which could be thick up to several hunderts of kilometers. We have to decide how much morphology and behaviour will be predefined and how much can be changed by the robot. Therefore we decided to **simplify the problem** first and simulate it using Webots. Starting with a few building blocks, the robot should evolve on a landscape with ice. The cost function could be to get as deep as possible and to check whether there is water (as a reward).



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


The system which will be build should consist a **basis station** to enable the evaluation of samples gathered during the expedition. 
