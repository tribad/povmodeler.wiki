# The Model Store Thread
This is a message thread that dispatches the messages between the model store and the [local model](the-local-model).
The two elements __coreIfc and mStoreIfc are mandatory for a direct linkage to the model store.
They are used for the communication into the model store.

The mMsgToModeller interface only contains a few methods that are needed to pass the incoming messages to the [local model](the-local-model).
Using an interface class here is done to prevent the model store thread from including all the headers that are needed for the implementation of the [local model](the-local-model).
As the mMsgToModeller member is a reference to the interface we must initialize it with the constructor of the CModelStoreThread class.

![Model Store Thread Overview](https://github.com/tribad/povmodeler/blob/develop/docs/png/Model/Realization/modeller/Model%20Store%20Thread_4.png)
