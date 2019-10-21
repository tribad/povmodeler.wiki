# Components
The original povmodeler has been a KDE application and supported the KPart interface to allow others to use the PMPart-class as a povmodeler model viewer.

So we have two toplevel components represented by the two main classes.

* [[PMShell|PMShell-Class]]
* [[PMPart |PMPart-Class]]

The PMPart class is not split into components. Like in [[my first idea|New-Component-Architecture]]

## Toolbars and Menubar
As the KDE components have been stripped from the code this easy incorporation into other applications will not work anymore. It seems for now that there is not even an alternate way in plain Qt5.

But this original architecture is the reason why the toolbars are populated from the PMPart-class and the PMShell menubar has been extended with the actions from these toolbars.

## Dockable Widgets
Someone later, so it seems from the source code, added the possibility to have some of the KMPart widgets undocked. The docking management has been put into the PMShell class by derivation from PMDockMainWindow, as the name of the class suggests.

Docking of some widgets absolutly makes sense. 
But which widgets are usefull to be undocked? 
And should it been done from the PMPart?

## Conclusion
To not start with a complete "make all new" it should stay at this for a while. 