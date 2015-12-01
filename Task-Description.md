##Goal of the mission

To discover **extra-terrestrial life** on a celestial body in the solar system.

### Assumptions

Finding ET life is a vague task. To tackle this problem we need to divide it in sub-problems and find the ground rules and restrictions in order to accomplish them.
- Life -> Water on celestial body
- Europa high probability of containing water
- Water not on surface -> assumed to be beneath thick crust of ice
- Thickness estimates to be 100m < T < 30km
- Europa distance = 390mio km = 16 light minutes -> no direct remote control / no human mission
--> autonomous robots
- if anything we know something about the surface but little to nothing about things beneath it -> we need adapting robots which evolve to specific needs
- We consider start, transport and landing on a planet or moon as problems which are already solved by astronautics. 

**Mission** 
The mission can be subdivided into several parts. 

To accomplish the mission given by the goal and the assumptions above we need robots which can adapt to the environment on the exoplanet. Since we don't fully know the environment it's nearly impossible to design a robot which can do the task. So we suggest co-evolving a robot in three stages:

### First stage - Simulation:
Maybe split in multiple parts
### Second stage:
Test Robot on earth
### Third stage:
co-evolving to adapt to the difference between earth and Europa


Our main goal is to build a **mobile vehicle** which is **autonomous** and **evolving**. It should be able to search for ET by verifying the **existence of water** on the exoplanet or moon. 

The **problem** we have to consider is how to reach the water. It might be under a crust of ice which could be thick up to several hunderts of kilometers. 

We have to decide how much morphology and behaviour will be predefined and how much can be changed by the robot. Therefore we decided to **simplify the problem** first and simulate it using Webots. Starting with a few building blocks, the robot should evolve on a landscape with ice. The cost function could be to get as deep as possible and to check whether there is water (as a reward).  

The **pre-evolved robot** will then be send to the planet to be finally adapted to the environment there. In this way it already has developed some skills, i.e. to drill through ice. 

The system which will be build should consist a **basis station** to enable the evaluation of samples gathered during the expedition. 