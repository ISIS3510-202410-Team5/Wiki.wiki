The following link includes a diagrams.net file with the arquitecture diagram:
https://drive.google.com/file/d/1o4v8h0jJCU9kfu_kDA2FmBnVfL1-Ey5_/view?usp=sharing  

## Levels of arquitecture
The arquitecture is composed of 4 layers. Views, ViewModels, Model, and DataAccess. 

### View  
The view layer of the arquitecture is the one in charged of interacting with the user and showing information. In the top of this layer, the navHost is found. This component contains all the other screens that are found in the app. Furthermore, the component besides it, NavController, is incharged of managing the control of the navigation. Meaning, keeping track of the displaying screen, and how each screen navigates to each other. This was done this way, in order to separate navigation logic with the logic of each view.

the home component has attached a ShakeListener, this component is a listener for the Accelerometer sensor in order to check when the phone is shaken to change view from home to PublishItem view. This is outside the layer because it does not present any information to the viewer. But it is beside it though to containing logic regarding navigation. 

### ViewModel  
the viewModel, as the name implies, is a layer composes mostly by viewModel components. This components contain the Binded data in the viewmodel pattern.

### Model
This layer contains mostly, business logic components and objects that the later layer display.  
The most important are the LoginModel, that contains logic of authentication; Product, that is an information object that represent a product in the marketplace, and shoppingCart, that is a collection of Products that hold the things that a user using the app plans to buy.  
Another part that was implemented, which is part of the model. There is everything related to leasing. In this case, we created a class for the consumption of the rental service. In this case, it was sought to divide the part of the permissions, to verify the user's permissions, and to ask him in given case to be able to obtain them and to update them. In this case, we also added functions to request the permissions, then we added functions to obtain the function in real time. This is especially to be able to obtain the gps services. Another occasion where it was divided in the same way for the case of obtaining the products from the database. In this case a class was designed to obtain the list of products, as part of the repositories. This is to set aside all the logic of obtaining the data. In this sense, this class also handles the use of data formats, so that it also formats them in the list that is obtained.  Also, ShoppingCart is implemented as a Singleton to ensure that all the app uses the same shopping cart. Especifically, the product logic and ShoppingCart viewModel consume this one resource, and access to it should be simultaneous through all the app. On the other side, a "User" model is included. This is here just to retrieve and hold the information of analytics about users using the marketplace app.

### DataAccess  
This layers is comprised mainly of Repository or Auth objects. This are the connection between the app and the databases needed to operate the applicationl.

## Design Pattern

### DTO
In order to manage the data coming from the database, it was necessary to use the DTO design pattern. This design pattern, briefly, is a design pattern that allows to format data coming from outside or from a source. This is to be able to be manipulated much easier and with consistency with the data types. In this case, this pattern was used to format the data coming from the firebase database products. This was done through the product class, where it is a data class, where the structure of the products that is necessary to manage it later.

### DAO
Then, another design pattern used was the DAO. This design pattern is closely linked to the one mentioned before. In this sense, this design pattern represents a class that manages the object CRUD. This means that this class will implement methods to create, delete, update, and obtain data from a database of that object. In this project, a product class was created that allowed us to obtain the list of products from the database. In this sense, it can also be considered a repository pattern, however, as only one method of obtaining the lists was implemented, the rest was not implemented. However, it is considered to be isolating the methods to interact with the database. 

### MVVM
Another design pattern that was used, and also already mentioned according to the architecture, was the MVVM pattern. In this case, this pattern allows a decoupled structure, with respect to the viewmodel view, where the logic and the view are separated, and above all, it is looking for an asynchronous structure with respect to the communication of the view and the viewmodel view. In this case, this pattern was designed in the project to be able to perform several tasks, within the different views. An example of this pattern was in everything related to the connection with the database. In this case, a product list view was created, then a product list view-model was created, then a logic was created to obtain data. In this case, the model-view allows the device to constantly listen to the database so that when it changes in the view, a change occurs and it updates itself. This model allows to have a constant communication with the database, so that it updates itself automatically.

### Singleton
Then, another design pattern on the class side was the singleton design pattern. This pattern allows having a single class throughout the entire application, this for where it is needed and not using resources unnecessarily. In this project, this pattern was developed in two objects. The first one was the database connection. This so that there is only a single connection throughout the application so that everyone consumes from it and the device only uses resources for that one. Then, another class designed in this way was the class that gets the connection to the location service. This, especially as it was only used for one function in the application. This helps so that if more functions are required in the future, only a single option and connection is used for the location service.        

