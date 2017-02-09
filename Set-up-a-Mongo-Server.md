## Set up software
First download and install [MongoDB](https://www.mongodb.com/) and build the [Mongo_Toolkit](https://github.com/BuroHappoldEngineering/Mongo_Toolkit).

## Set the right Mongo path on your computer

* 1. Write path in the search field on you start menu.
2. Open "Edit the system environment variables".

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Path.PNG)

* 1. Open "Environment variables" window.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Enciromental%20Variables.PNG)

* 1. Locate "Path" variable.
2. Open "Edit" window for that Variable.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/EditPath.PNG)

* 1. Locate your MongoDB\Server\3.4\bin folder and copy that path to the System Variable.
2. Click OK

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/CopyLink.PNG)

## Set up a local Mongo Server in Explorer

* 1. Locate the folder where you want to set up the server.
2. Hold shift and right click on the folder.
3. Open command window in that folder.
![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Open%20cmd%20in%20folder.PNG)

* 1. Write "mongod --dbpath .\" and press enter. You have to keep this window open to keep the server open. 
![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Write%20Command.PNG)

## Set up a local Mongo Server in Grasshopper

* 1. Locate the path for the folder where you want the server and copy that into the Grasshopper canvas.
2. Plug the path into the MongoServer component.
3. A command window pops up and automatically calls "mongod --dbpath .\". You have to keep this window open to keep the server open.
![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Grasshopper%20setup.PNG)