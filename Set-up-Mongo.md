## Set up software
First download and install [MongoDB](https://www.mongodb.com/) and build the [Mongo_Toolkit](https://github.com/BuroHappoldEngineering/Mongo_Toolkit).

## Set the right Mongo path on your computer

* Write path in the search field on you start menu. Open "Edit the system environment variables".

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Path.PNG)

* Open "Environment variables" window.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Enciromental%20Variables.PNG)

* Locate "Path" variable. Open "Edit" window for that Variable.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/EditPath.PNG)

* Locate your MongoDB\Server\3.4\bin folder and copy that path to the System Variable. Click OK.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/CopyLink.PNG)

## Set up a local Mongo Server in Explorer

*  Locate the folder where you want to set up the server. Hold shift and right click on the folder. Open command window in that folder.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Open%20cmd%20in%20folder.PNG)

*  Write "mongod --dbpath .\" and press enter. You have to keep this window open to keep the server open. 

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Write%20Command.PNG)

## Set up a local Mongo Server in Grasshopper

* Locate the path for the folder where you want the server and copy that into the Grasshopper canvas. Plug the path into the MongoServer component. A command window pops up and automatically calls "mongod --dbpath .\". You have to keep this window open to keep the server open.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Mongo%20Wiki/Grasshopper%20setup.PNG)