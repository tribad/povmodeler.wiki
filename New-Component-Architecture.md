# First Ideas
The PMPart should be realy split into the two components GUI and Model. And only global functions and data should stay in PMPart.

The communication should be done through interface classes. This way the classes that gets visible to the different components are limited to the ones needed in the interfaces. The usage of signals and slots should be limited, as this mechanism prevents us from using multiple inheritance.
That means not to exclude signals/slots completly, as they are very usefull. But it should be thougth carefully about using them.

![new-architecture](https://github.com/tribad/povmodeler/blob/master/docs/images/uml/png/Model!Design!povmodeler!Global%20Component%20Architecture_7.png)

It looks a bit strange but this way the components are going to be isolated. Starting point would be the communication between Shell and Part.