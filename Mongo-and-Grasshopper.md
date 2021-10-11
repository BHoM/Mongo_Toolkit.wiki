# **MongoAdapter**

Using Mongo with Grasshopper can be useful if you want to store a lot of data or use the data you already have stored in a script. 

To create a **MongoAdapter** in Grasshopper you need to use BHoM. Either search for _MongoAdapter_ or use _CreateAdapter_ and right click your way to a _MongoAdapter_. In the adapter you need to specify a _serverName, databaseName_ and _collectionName_. 

From this adapter you can use the _Pull_ or _Push_ components to get data to and from Mongo.  

![mongo](https://user-images.githubusercontent.com/89078569/136761800-ca4abf16-4833-4b65-8374-e11d1cdc206a.PNG)

# **Requests**

To filter your data when using the _Pull_ component you can make a request. To do so you need to use a **CustomRequest** component. Either search for _CustomRequest_ or use _CreateRequest_ and right click your way to _Data, Requests, CustomRequest_. 

Create a panel and write your request there. For example if you want to get everything that has a _ResultCase_ as _100_ you will write: **{$match:{"ResultCase":100}}** in your panel. See _MongoDB queries in a Nutshell_ for more queries. 

If you need to make really advanced request that require multiple lines, you can do one _CustomRequest_ per line and then feed them into a _BatchRequest_.

![mongo2](https://user-images.githubusercontent.com/89078569/136762266-71475909-2693-45b8-b2fe-33f1b02b619a.PNG)
