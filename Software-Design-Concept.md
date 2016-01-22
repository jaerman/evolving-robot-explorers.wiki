#Software Concept
The software of the robot has to be tightly intertwined with the hardware of the robot. As mentioned in the section Hardware Concept, there exist four components of the hardware: satellite, surface robot, driller robot and diver robot. All these components need suitable software. 

##Satellite 
The Hardware Concept section already states that an existing satellite can be used, i.e. from the JUICE program. As the task of the satellite are common ones, it assumed at this point that no extra software has to be developed for this part of the hardware and already existing resources can be used. If needed, minor adjustments can be made to the software. 


##Surface Robot
As the surface robot has the major task to build the basis for the driller robot, the software can be fixed and does not have to evolve. It has to accomplish the following tasks: 
* Control of the morphology change of the driller robot
* Analysis of the samples 
* Communication with the satellite/earth
* Taking photos
* Taking samples from the surface 

The surface robot can be seen as some kind of base station of the other robots and has only to fulfil tasks which are already well implemented. 

##Driller Robot
The driller robot is able to change its morphology. Therefore a (Recurrent) Neural Network is used to enable its adjustment to the environment. The Neural Network will be pre-trained on earth to shorten the runtime of the project in space and to ensure that the Neural Network will work correctly. On the flight to Europa, the Neural Network will be adjusted based on new, more precise data, s.t as soon as the robot arrived on the moon or exoplanet, the Neural Network only has to do minor adjustments based on the exact conditions. 
The fitness function of the robot is to drill as deep as possible into the ice crust. The maximum reward is given when the robot finds a huge amount of water/the ocean under the ice crust.  

Before starting to drill deeper into the ice crust, the current environment will be checked, i.e. if there is granite in the ice, and the suitable drilling module is installed. 
As the robot can reconfigure itself when needed, a morphology change must be triggered by the software. This is done when the robot in its current configuration gets stuck and is not able to reach its goal, meaning to get deeper into the ice crust until water is reached. The reconfiguration of the robot can follow different criteria, i.e. the robot could measure first how much resistance exists when he gets stuck and tries to drill and based on this value it can choose new drills. For the decision different sensors included in the robot can be used. 
 
This can be compared to the ontogenetic and phylogenetic perspectives of learning presented in the fourth ShanghAI lecture by Verena Hafner. The ontogenetic level is the neural network which lets the robot learn skills during its lifetime. The phylogenetic level is the change of the morphology which is a change of the generation of the robot and can be compared to the evolution of the human. 

The driller robot can as well gather samples while drilling into the ice crust. This is a standard task which does not need learning and therewith it can be implemented as a standard routine. The decision when to gather samples could either made on a time basis or when deviations from the standard conditions are encountered, like temperature changes. 


##Diver Robot
The diver could consist of a fixed morphology (see The Submarine), a changeable morphology (the Snake) or it could have an morphology created by Artificial Evolution. Based on this, the software could either be kept fixed or being evolved as well. 

Common for the software for the robot is, that the following tasks have to be fulfilled with the system in the end: 
* swimming, s.t. the robot can swim in the ocean to fulfil its task
* communication with the Driller, s.t. it can find back to the driller
* navigation under water, s.t. it knows which parts it has already explored. This can be done, i.e., relative to the driller position
* gathering of samples, this means that it can use one of its tools to get sample i.e. by pulling water 
* testing of samples, s.t. it knows what kind of samples it already has found, this is only a basic pre-test as further testing is done using the surface robot
* testing the water temperature, s.t. geothermal activity under water can be recognized  

The software includes therewith a set of samples which are hoped to be found. Having found all of those samples (--> testing of samples) or having explored the ocean and gathered samples from different parts of it (--> navigation under water), the driller could swim back to the driver robot and being pulled up back to the surface again. 

As we expect earth-like conditions in the ocean on Europa, at least the software of the fixed morphology could be fixed as well. In the case that we use the changeable morphology, it has to be further clarified if a fixed behavior is implemented regarding its parts or a strategy should be evolved. For Artificial Evolution it is necessary to evolve the controller and the hardware, to design for emergence. This could be quite hard in this case as we have to fulfil a lot of specific tasks and we have to consider controller, hardware and environment to create them.  

