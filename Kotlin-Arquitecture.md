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
**Aqui poner explicaciones mas detalladas de lo que se implemento**.  
ShoppingCart is implemented as a Singleton to ensure that all the app uses the same shopping cart. Especifically, the product logic and ShoppingCart viewModel consume this one resource, and access to it should be simultaneous through all the app. On the other side, a "User" model is included. This is here just to retrieve and hold the information of analytics about users using the marketplace app.

### DataAccess  
This layers is comprised mainly of Repository or Auth objects. This are the connection between the app and the databases needed to operate the applicationl.