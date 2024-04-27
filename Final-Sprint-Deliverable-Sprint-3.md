# Final Sprint Deliverable

## 1. Eventual Connectivity Solutions:  

### Feature:  

### Juan Eventual Connectivity solutions and explanation(Login, SignUp, and UserInfo):

To protect the Login, SignUp, and UserInfo views, an on-demand verification was performed with each corresponding button to check for internet access before attempting to execute the function assigned to the button. The views function normally even if they do not have internet, but they do not allow the user to use functions that require internet. Therefore, if the user wants to log in, the internet connection is checked first. If the user has any type of internet access, they are allowed to perform the function. If there is no internet available, the function the user wants to use will simply not run, and a toast message will appear on the screen informing the user that there is no internet connectivity. The types of internet checked are three: the first is WiFi, which is one of the most conventional; the second is the use of mobile data; and the last, which is less common in mobile phones, is the use of Ethernet, but there is always a possibility that the user might use it, so it is also checked. If any of these three are functioning, the button's function will be allowed to run. Being an on-demand protection allows saving resources by not having a listener constantly checking in the view if there is internet. However, it is possible to use this type of protection since the view does not require constant internet connection; it is only needed at specific times. The buttons specifically protected are: in the login view, the Sign In button; in the Sign Up view, the Sign Up button; and in the Info view, the Save button.

### Samuel Eventual Connectivity solutions and explanation(List of products, SearchProducts):

Within these views, actually the main functionality that in the case of both is to list products, in one is to show them to the user as such and the other is to filter it. In order to achieve these functionalities, the device connection is made to bring the products from the database. At this point is where the strategies used to protect each of the two views mentioned are found. When the user is in the Home view, he can recognize a button at the top called "Search product", in this specific case a check or rather on Demand was performed. If the user clicks the button and is logged in, the operation should be normal and let the user enter the product listing view. Then, if the user does not have connection, this button does not perform the action of sending the user to another view, but instead it will display a message on the screen, where it is mentioned that the device does not have internet. Then, in this specific case, a general connection check is performed, including wifi and mobile data. Then, if the user is able to switch to the view and has a connection, everything works normally. However, in case of connection failure, the view is always listening for a connection in order to update the product list. Therefore, if in this chaos the connection drops during the view, the device will display a message telling the user that the content being viewed may be out of date, because there is no connection. Similar case happens with the list in the search product view. Here in this part there is also verification of both wifi and mobile data. Now, the first strategy of verification on Demand, is because as we start from a view that has no connection to one that needs connection constantly, it seems necessary to only perform the verification or act when there is no connection before moving to the view that does need it. However, when we are in the product listing and product search view, since it needs constant connection, it is going to perform the verification as many times as it is required to look at the online database.In this case, if there was a connection once, which there really had to be because if you go to the view at some point had a connection, then when there is a connection the data will be saved in cache, so that when the user loses connection he can continue to see the list of products. The same thing happens for the product search. Then, a second activity is performed and if the product images have already been consumed, it is saved on disk, to show it to the user without processing the image more times.  

### Martín's Eventual Connectivity Solutions and explanations

For the Home screen, a query is done in order to display users on the app. This is always done online, when network connection is lost, a generic fallback is showed warning the user about the connectivity failure. This was done this way because caching the amount of users in the app doesn't really make sense since this number is expected to change constantly in a real setting. And because it functions as the first place where the app can notify the user that the connection was lost.   

For the publish product screen, since this functionality and screen needs the connection to allow the correct publishing off a product. The screen is replaced by a generic fallback indicating the user that there is no network available.

At last, the cart has for the loading of its content. This strategy is hard to explain. From the detail screen, whose can be loaded either from online or cache, the information is then added to a object in memory for the UI and at the same time uploaded locally to roomDB. So, the add product to shopping cart is a online first. Meanwhile, the loading of objects in the cart, when opening the app is done always offline. At the same time, the user can remove objects from the cart with either connection or no connection. The removing objects from the cart removes it from the memory object and the database. Finally, the purchase button works but online only, due to it representing a transactiont that involves several parties, the safest way to work around it is to block the functionality. 

## 2. List of Functionalities Implemented for the sprint:  

### List all the features that you will deliver in this sprint (including those that you already had in Sprint 2).
**Done during Sprint 2**  
* Navigation between screens
* Login 
* Signup
* Access Firebase Firestore to get available products around you
* Use of Accelerometer sensors to navigate from the Home screen to Publish screen
* Use of light sensor to detect when a photo is too dark to be taken.
* ShoppingCart (able to add products to the shopping cart and remove them)  

***

  **Done during Sprint 3**  
* Detail Product Screen
* Aditional Screen in Sign-up to register user information
* Persistence of shoppingCart
* Protection of Login, Signup, Home, Search Products, ShoppingCart, PublishProduct screens
* Persistence of shoppingcart contents
* Able to buy contents of shoppingCart
* Cache for images using glide

### Specify what are your BQs for this sprint.
- BQ: How many diferent books have been posted for sale by category in the last month?
It is a type 4 question because it benefits mostly vendors and stakeholders. It benefits them by showing data about popular types of products, in which then, these vendors can plan market strategies to increase their sales in the app.  
  
- BQ: How many items have been bought in the last month?
It could be considered a type 3 question because it directly correlates with how much the users are using the buy feature from the shoppingCart. And according to these, be able to adjust things like space reserved for the shopping cart and such.  
  
- BQ: How many users, classified by semester and career, have an active account in the app in the last month?
This is a type 4 questions, because vendors can use this information to segmentate their products or develop new strategies to increase their sales by targeting specific types of users in the app

### Specify what is your eventual connectivity strategy(ies).

- On Login, SignUp and info View it is used On demand Strategies with the button as it is explaines above.
-For the case of the strategies used in the protection of the product listing and product search views were: For the case of the connection verification strategies, it was both on demand, for the opening of the view, and back to back service for the case of the view as such. Then, for the case of the cache strategies were the Network falling back to cache, since if the connection is dropped the user is shown the last available update of the books. In addition, the Cached on network response strategy was used, since whenever there is a connection, a duplicate of the list of products in the application's cache will be made. Then, for the case of storage type, a disk cache was used with glide, and a cache in ram, created from 0.

- In general, the app uses the firebase firestore cache, that takes up around 100 mb. 
- For the Home screen, a generic fallback is used to warn the user about no connectivity.  
- For publishing a product, the functionality is completely shutdown until the device regains connectivity
- For the shoppingCart, adding products works by implementing online first strategies. While, the loading of its contents when openning up the app is done always offline. 

### Specify what is your local storage strategy(ies).

- For local storage in images when a picture is taken it is saved in disk.
- The app uses a RoomDB to store the products of shoppingCart
- For local management or local strategies. Shared preferences were used, where this method is used to save the meters or distance that the user wants to filter the products when the filtering by location is activated, in the product search view.

### Specify what is your multi-threading strategy(ies).

- For displaying the image it is used a launcher which it is used to pick an image from the galery in a asynchronously way, this makes that then the image is handled in an async way on the main thread when picked an image.

- For the Login,SignUp and Info view it is used a coroutine IO because it is used for conection with firebase.

- Among the strategies used for multi-threading, within the product listing, product search and product detail views, the coroutines offered by kotlin are used. In this case the launch methods are used, with the viewmodelscope, and the default or uncofined thread, to obtain the user's location in real time. This thread is chosen, so that it is a process that is very much in the background and does not affect the main thread while this operation is being performed, in addition to the fact that accessing this data can take some time in some cases. Then, for the case of the functionality of searching for related products, a combination of the main thread is used to update the view and a combination of the IO thread, this to be able to obtain data from the cache that is in ram of the products. This with the same view model scope. Then, another one that is used is another way of launching threads, which is with the launch in method, with the same viewmodel scope, and in the default thread. To obtain the data in real time from the database, and always know if it has to be updated or not. Then, another method of launching threads is used, by the main thread, this to obtain the selected product and to be able to launch the product detail view. This so that the main thread has to be modified to obtain the selected product. 

- The connection to the RoomDB has to be done through coroutines using IO Dispatchers. Furthermore, the contents brought by the roomDB, have to be mapped to classes that the UI can interpret. Due to this, coroutines using Default Dispatchers are used to make this traduction. At last, the updating of the objects used for the UI are done with Main Dispatchers. So, to put it in a way, In the main thread of UI, calls to the database are done through IO Coroutines, these then fire Default Dispatchers coroutines in order to map content.  
- For the navegation from Home to Publish Product, a Accelerometer sensor listener is registered as soon the app opens the home screen. Then, the callback function onSensorChange, runs Default Coroutine to get the values of the listener and make a mathematical calculation. Then, if the result of this calculation is higher than a threshold value, it fires a coroutine with Main Dispatcher to navigate from Home to publish product.

### Specify what is your caching strategy(ies).

- In the case of caching strategies, the two available ones are used in terms of where the information is stored, which is ram and disk. In the case of ram, a ram structure is created in the app to store the list of products whenever there is a connection. Then, in the case of images, the disk is used, with the glide option. Then, talking about the catching strategies as such, 2 are used as mentioned in the previous paragraph. Again, the strategies used were: Network falling back to cache and Cached on network response. In the case of Network falling back to cache, this is used so that when the user is in the product listing view, if there is a connection, the network version is shown, however, when the connection is lost, the last version of the available list is shown. Then for the Cached on network response strategy is used so that whenever there is connection the product list is duplicated in the structured one created.

- On the other hand, the app has underneath it the cache configuration for firebase firestore DB. That takes around 100 MB of storage. When trying to retrieve queries to the database when there is no network connection, it loads previous query result that it stored.


# Group Competences:  

## Ethics Video: 
The video can be found on the following link:  https://youtu.be/DPQXpAWEkfk

## Note about Group Milestones: The group milestone is used normally for labors that dont require code and dont require the attachment of a new branch. Please take into account this information about this milestone. These milestones are all in the kotlin-code repository

## List of Contributions  

### Martín's contributions:
- sharedPreferences usage and modification screen to edit shake threshold  

- RoomDB for shoppingCart contents in ofline mode  

- Firebase firestore settings  

- Protection for home, Publis product and shopping cart screens when there is no conection  

- Editing and uploading the Ethics component video  

- Analytics Pipeline for Type 2 questions left over from Sprint 2


### Samuel's contributions:

- Creation of the connectivity repository.

- Creation of the detail product view.

- Protection of eventual connectivity for the listproduct, searchproduct and detailproduct view.

- Creation of the view for UserInfo.

- Creation of all the product detail info

- Creation of the product search cache functionality.

- Creation of the cache structure.

- Creation of the location connectivity.

- Disk cache used by glide on the list product.

### Juan Felipe's contributions:

- Creation of the bucket for the post Items.

- Creation of button and funtionality for displaying images of the galery.

- Creation of button and funtionality for Uploading displayed images to the buckets

- Local Storage of the images captured with camera.

- Protection of eventual connectivity for the Login,SignUp and UserInfo views.

- Creation of the view for UserInfo.

- Creation of all the user info Functionality.

- Creation of new collection for users information and also added more fields and a new dto named UduarioDTO.
