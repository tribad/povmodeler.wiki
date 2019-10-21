# First Ideas
The PMPart should be realy split into the two components GUI and Model. And only global functions and data should stay in PMPart.

The communication should be done through signals and slots, and by using interfaces between the components. This way the classes that gets visible to the different components are limited to the ones needed in the interfaces.

![new-architecture](https://github.com/tribad/povmodeler/blob/master/docs/images/uml/png/Model!Design!povmodeler!Global%20Component%20Architecture_7.png)

It looks a bit strange but this way the components are going to be isolated. Starting point would be the communication between Shell and Part.