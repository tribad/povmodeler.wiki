# Main Classes
The logging thread is needed because the model store needs it to use it as logging facility. So this is why we have it here defined. It should be started before the model store thread is started as this initializes the model store.

The model store thread handles the communication with the model store. In the first version this will be done directly to the linked code but may change later to a server instance serving multiple modellers.

![Main Classes](https://github.com/tribad/povmodeler/blob/develop/docs/png/Model/Realization/modeller/main_3.png)