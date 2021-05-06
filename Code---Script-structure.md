## General

In this project, we tried to keep the actual scripts which control the behaviour/appearence of an object (called **Base Scripts**) as modular as possible, and create the app flow via the Unity Event system. So there are many scripts which only control one aspect of a gameobject, e.g. scaling the object, or lerping between two colors. Then, you can hook up these scripts into Timers via Unity Events, which then control when the change happens.

## Base Scripts
You can find all of the modular base scripts, which directly control the behaviour or appearance of a gameobject in _Assets/Scrips/BaseScripts_
There are scripts for a lot of functionalities, e.g. Lerping a Texture, playing Sound, changing colors, teleporting the player and so on.

## Event Timers
As most of the content in this app is linear, it can be controlled by a simple timer. The "`EventTimer.cs`" script provides such a timer with an easy to use interface. Just add the script to any Gameobject, and increase the size of the objects list. Each object can have a time, when it will be triggered. You can add "Event Start" events, which can then be populated with other components. You can choose an action that should happen by attaching a base script to the component and then hooking up that script inside the Unity Event. You can either set the "EventTimer" script to start by itself (by activating the "selfInit" bool), or activate it through a Unity Event. When the timer reaches the time you set for your object, it will trigger the method you provided.

A short video tutorial on this can be found here: [Vimeo - EventTimer Tutorial](https://vimeo.com/546054388)

## Interaction
Simple interactions are also possible within the system. You can add the `PointerEventReciever.cs` to a GameObject which has a collider, so that it can pick up interactions from the "Laserpointer" on your controller, and convert it into Unity Events. 
You can also pause the excecution of the event timer, by triggering an object via the "Wait for Callback" function. This will pause the event timer, until a callback from the script has been recieved (See "TurnEarth.cs" for an example implementation).
There also the possibility to collect events until a certain event treshold is achieved with the `EventCounter.cs` script. This can be used in cases where, for example, 5 indipendent objects should be triggered, before continuing with the main storyline.

