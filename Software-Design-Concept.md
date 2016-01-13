#Software Concept
The software as the robot has to be tightly intertwined with the hardware of the robot. As mentioned in the section Hardware Concept, there exist four components of the hardware: satellite, surface robot, driller robot and diver robot. All these components need suitable software. 

##Satellite 
The Hardware Concept section already states that an existing satellite can be used, i.e. from the JUICE program. As the task of the satellite are common ones, it assumed at this point that no extra software has to be developed for this part of the hardware and already existing resources can be used. If needed, minor adjustments can be made to the software. 


##Surface Robot


##Driller Robot


##Diver Robot
As the diver robot has a fixed morphology and the conditions are considered being similar as on earth, there is no evolution necessary. This means not only the morphology but as well the software is kept fixed. 

The software for the robot has to implement the following functions: 
* swimming, s.t. the robot can swim in the ocean to fulfil its task
* communication with the Driller, s.t. it can find back to the driller
* navigation under water, s.t. it knows which parts it has already explored. This can be done, i.e., relative to the driller position
* gathering of probes, this means that it can use one of its tools to get probes i.e. by pulling water 
* testing of probes, s.t. it knows what kind of probes it already has found 

The software includes therewith a set of probes which are hoped to be found. Having found all of those probes (--> testing of probes) or having explored the ocean and gathered probes from different parts of it (--> navigation under water), the driller could swim back to the driver robot and being pulled up back to the surface again. 


#  Software Design Concept - First Ideas
Usage of an Recurrent Neural Network (RNN) to enable the robot to adjust to its environment. The RNN is pre-trained on earth and will adjust further on the exoplanet or moon. 

## fitness function(s):
- get deeper (into the ice) until extensive amount of water is reached

## connection to hardware: 
- when the robot gets stuck with its current morphology and has not reached ice, it could  be an option to trigger a morphology change --> like in a lifetime of a human, certain skills are learned during lifetime but some features changed from generation to generation 
-model
-descriptions 