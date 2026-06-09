this document serves the beginnings of a wiki and a place to take notes

# goal
the goal of this project is to develop an aeroponics system that can be mounted in front of a window. In my apartment, the ideal window is a couple meters in the air. Mounting a typical aeroponics setup with its water reservoir that high is impractical and scary.

thus, having the reservoir separate from the plants and keeping the plant container(s) lightweight is ideal.


## why aeroponics?
less water usage, typically greater yields, more complexity and thus more things to control and think about :).

## why start with spinach?
it has a fast growing period, it's widely studied, and my wife eats a lot of it.

## re: 3D printing
3D printed parts are not straightforwardly food-safe nor watertight. With that said, 3D printed parts are ideal for things like mounting brackets or tube guides, but must not be used in anything that could interact with the nutrient solution.


# experimentation
why do experimentation in the first place? because science is fun and also aeroponics is more prone to sudden, catastrophic failure (1). further, experimentation inform us to the ideal configurations and setup.


1.Lakhiar et al, Monitoring and Control Systems in Agriculture Using Intelligent Sensor Techniques: A Review of the Aeroponic System. https://onlinelibrary.wiley.com/doi/full/10.1155/2018/8672769

## also what determines success?
- plant height
- number of leaves
- root length
- root qty?

based on: Jain SK et al, Study of a horizontal growth chamber aeroponics system for spinach. https://www.doi.org/10.33545/2618060X.2025.v8.i7j.3282


## what to measure?
- temperature
- humidity
- light exposure
- supply flow rate
- return flow rate
- spray time
- spray frequency
- EC
- PH

## what to control?
- humidity
- light exposure
- flow rate
- spray time
- spray frequency
- EC
- PH
- sprayhead configuration
- plant container configuration (parallel vs series)


### series configuration:
```
        __________       __________
       |plant     |     |plant     |
_______|container |_____|container |____
|       ----------       ----------     |
|                                       |
|                                       |
|  supply                               |
|<-line          _______________________
|               |
|      return ->|
|        line   |
[pump]----------
```

### parallel configuration
```
        ___________
        |plant     |
   -----|container |----
   |     ----------     |
|--|     __________     |
|  |    |plant     |    |
|  -----|container |----|
|        ----------     |
|                       |
|  supply        _______|
|<-line         |
|               |
|      return ->|
|        line   |
[pump]----------
```

TODO: for a parallel system, calculate the flow difference based on how perfect the manifold is.


# system design
as established earlier, the plant container(s) will be separate from the reservoir.

the system can be broken into three subsystems: the reservoir, the plant container, and the microcontroller. the reservoir and the plant container(s) will be connected via tubing. the microcontroller will be connected to both the reservoir and the plant container in both the sensors and actuators.

```
 -------------------
| plant container   |
|                   |
| ----------------- |
|| spray system    ||
||                 ||
||- tubing         ||
||- connectors     ||
||- spray heads    ||
| ----------------- |
|
| ----------------- |
|| sensors         ||
||                 ||
||- humidity       |--------
||- temperature    ||       |    -----------------------
||- lumen          ||       |   | microcontroller       |
| ----------------- |       |   |                       |
 -------------------        |   |-raspberry pi zero 2   |
|^|            | |          |   |-pump relay            |
| |            | |          |---|-sensor breakout       |
|s|            |r|          |   |-linear power supply   |
|u|            |e|          |    -----------------------
|p|<- tubing ->|t|          |
|p|            |u|          |
|l|            |r|          |
|y|            |n|          |
| |            | |          |
| |            | |          |
 -              -           |
|x|flow sensors|x|----------
 -              -           |
| |            | |          |
| |            |v|          |
 -------------------        |
| water reservoir   |       |
|                   |       |
| ------------------|       |
|| sens & acts     ||       |
||                 ||       |
||- pump           ||       |
||- temp sensor    ||       |
||- EC sensor      |--------
||- PH sensor      ||
||- float sensor   ||
| ----------------- |
 -------------------
```

## microcontroller

### sensors and actuators
3.3V

## nutrient solution reservoir
the reservoir will contain the bulk of the nutrient solution, remain on the ground, and house a pump. it will also contain a temperature sensor, EC sensor, PH sensor

## plant container
why parallel??

### plant container requirements
the container must be food-safe.
the container must not be clear.
the container must be easily made watertight.
the container must be reasonably lightweight (<800 g).
the container should be relatively cheap and easily accessible.
the container should allow for easy maintenance and reusability.
the container should be easily scalable, reproducible, and controllable.

#### re: scalability, reproducibility, and controllability
one (seemingly common) approach is a large tote or a big PVC tube that holds a lot of plants. this offers the benefit of simplicity and system inertia, but does not match the requirements of this project for a few reasons. the most interesting issue is how easily they lend themselves to experimentation.
- how easy is it to test three different configurations and control everything else?
- how easy is it to ensure the nutrient solution is identical for all three systems?
- how much space does the experiment take up?
- would scaling up the system change its behavior?

with these questions in mind, a large tote or a big PVC tube does not seem ideal.

#### how about a smaller tote box?
something like the 5,5L BAUHAUS Eurobox seems great. The box and material are food-safe (polypropylene), weighs about 550 grams, costs 4,39 for the box and 7,80 for a lid (ouch on the lid), and otherwise checks all the boxes.

##### alternatives to E-3201 BAUHAUS Eurobox lid
TODO :3
