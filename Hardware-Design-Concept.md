# Hardware Concept

The system has four components:
- **Satellite**
- **Surface Robot**
- **Driller Robot**
- **Diver Robot**

# Satellite

The Satellite is used for communication with earth and surface robot, navigation and gathering more accurate information about the surface of the moon.

Our project assumes that a satellite already orbits the target. This can give us more information about chances of life on the moon or on where to land our robot mission best.

The satellite could be from the [JUICE program from ESA](http://sci.esa.int/juice/50069-spacecraft/).

# Surface Robot
Power supply, set of tools, probe (samples?!?) analysis, communication with earth/satellite, moves over surface, take photos, take probes (samples?!?), carries Driller

## Power Supply

We assume to get enough power from an [Radioisotype Thermoelectric Generator (RTG)](https://web.archive.org/web/20121031104143/http://bellona.no:80/bellona.org/english_import_area/international/russia/navy/northern_fleet/incidents/37598) and a solar panel.

## Morphology

`// TODO`

## Movement

`// TODO`

## Tools

# Driller Robot

The *Driller Robot* is a tube formed robot thats main goal is to drill hundreds of meters through the ice crust in order to find liquid water.

![Driller](https://raw.githubusercontent.com/jaerman/evolving-robot-explorers/master/material/Driller.png)

Because of a cable connection to the surface, the *Driller* can be pulled up and stored on the *Surface Robot* again or it is reconfigured with a different hardware stack and send down again.

## Morphology

The *Driller Robot* has a tube formed body. While its ends are heatable drills, the middle parts of the tubes consists of hardware *slices* and can be stacked in different combinations and result in various body length.

### Parts

#### Heated Drills

The drills on both ends are heatable. This ensures a combination of drilling and melting through the ice.

![Drill](https://raw.githubusercontent.com/jaerman/evolving-robot-explorers/master/material/Drill.jpg)

#### Ice hooks

Ice hooks allow the *Driller* to maintain a fixed position in the tube and also to correct its vertical alignment.

#### Probes Gather Tool

Smaller drills to the side, that could loose material and suck it in to take is as a probe.

#### Sensors

- Acceleration
- Gyroscope
- Temperature
- … (search for standard sensor set for current missions)

## Connection to Surface Robot

The connection to the *Surface Robot* is done through an *Inside Out Cable* and allows communication, power supply and pulling towards the surface. While the tunnel above the driller freezes again, this cable allows to let down even more cable, so the *Driller Robot* is able to move further down. Additionally because of this feature, the cable is stored on a cable roll _on the surface_ instead of in the *Driller*.

## Power Supply

The *Driller Robot* is connected to the surface robot via cable and can get power through this connection. If it is possible to fit an RTG inside, this can be used as well.

# Diver Robot

The *Diver* is a small submarine like robot, that autonomously dives in the ocean to search for life by taking probes, etc.

## Morphology

The diver robot has a rather fixed morphology as we assume to find a liquid in which we can navigate/dive like under earth conditions.There are many possibilities to design and evolve the diver. Here are some ideas:

1. _The Submarine_:
We already build robots to explore our oceans and thus can use this expertise to design a suitable robot for the given task. The design has to be adjusted to the moons environment and depending on the size can be used as a mobile laboratory or even as a host of tinier robots.

2. _The Snake_ : This design is inspired by multiple already existing robots. It usually consists of many conjoined repeating parts. Due to its design it can swim in water and slide on land(sliding could help explore connected water bubbles in the crust/the ocean floors if there are any) and every part can be detached/reattached in any order. Parts could be left for communication or to adjust the lenght of the robot and leave broken parts behind. A few broken parts don't impare the movement too much and can be draged along at the end(or pushed at the front) of the robot.

3. _Artificial Evolution_: Evolution takes a lot of time but it could be worth it. We could evolve robots to explore earth's oceans and then further evolve them to adapt to europas environments. Or take a different approach and evolven them at their destination.

(insert pictures)

## Tool set

The diver needs to be able to "see" and to communicate with the *Driller*, which could be provided by a sonar component. It needs tools to take samples and possibly analyze them on the spot or bring them back to the *Driller*. Some kind of camera(maybe with a lightsource) could be interessting for us on earth. Other usefull sensors: 

- odometry sensors, to estimate the robots position relative to the starting location
- thermometer
- lightsensors(maybe there is some kind of light under the crust...)
- everything else we forgot...

## Power Supply

The diver could potentially hold rechargeable batteries and recharge by connecting to the *Driller*. If it is possible to fit an RTG inside, this can be used as well.

Scientists suspect the existance of warm water curents under the crust. These could provide energy in form of heat and motion(and be used as a cheap method of transportation)