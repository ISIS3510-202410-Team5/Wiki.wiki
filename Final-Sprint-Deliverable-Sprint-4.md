# Final Sprint Deliverable

## App's value proposition:  
The value proposition that we developed during the first sprint, indicated that it gives space for students in search of academic resources to connect with buyers that have the academic resources they are looking for. Thanks to the post product and search products functionalities, this can be done in a confortable and easy way for our users. For the business questions, specifically the type 2 questions implemented, help the user reassure that his needs are being met, and that they can other products that they may need basing of related products and the products most bought by other students.  
The app has two main sources of revenue. The first one consists in commissions of sales inside the app. The second revenue source consists in alliances with common brands that university students know or frequently buy from. (for items like stationary). The first revenue source is common practice within the market of marketplace apps. The second revenue source was selected because the first one may not be enough due to low sales during the app launch and life period. We believe that this revenue model keeps the value proposition for both the team and our users. Due to not taking considerable part of sales between users, we mantain the app open for new users.  
For collected data, we keep information about the purchases of users, and products published. With this information we use them to help connect users with products that they may want in order to improve their experience in the app. 
## Micro-optimization strategies  
Due to time limitations, we where not able to implement fully micro-optimizations strategies within the app fully.  
We followed the recommendations of not using iterators for the collections of products that are displayed in the app through the search screeen, shopping Kart and so on. 
## Functionalities and design details implemented: 

### Features:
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
* Protection of Login, Signup, Home, Search Products, ShoppingCart, PublishProduct screens
* Persistence of shoppingCart
* Persistence of shoppingcart contents
* Able to buy contents of shoppingCart
* Cache for images using glide

***
**Done during Sprint 4**
* Post a product to the app working
* Upload the image of a product to the app's firebase storage
* Cache the contents of the post product form
* Persist the contents of the post product form
* Display the recomended categories in the home screen and then show the products of said category
* Added profile for user With its views
* Password Recovery option
* Added image for user profile
* Editing user info 
* Added new info for the user
* UsuarioDTO created
* Use of Glide for profile image
* Recovery Password view-Edit user data view-Edit User image view
* Start a chat with a product owner
* Intercat via chat with a client
* See al the chat details

### BQs implemented:
**Done during Sprint 2**

* BQ: What are the closest products near my location? . We considered this question a type 2 because the user is the one that consumes the answer of the question. Furthermore, their experience is enhanced by being able to filter his options with products that are around him

* BQ: How many other students have found resources in the app? This is a type 2 question. It is shown to the user with the objective of giving a sense of security. To assure the user that, just like N number of students have solved their academic resource problem, the user will find what they need for their study.
***
**Done during Sprint 3**
* BQ: How many diferent books have been posted for sale by category in the last month? It is a type 4 question because it benefits mostly vendors and stakeholders. It benefits them by showing data about popular types of products, in which then, these vendors can plan market strategies to increase their sales in the app.

* BQ: How many items have been bought in the last month? It could be considered a type 3 question because it directly correlates with how much the users are using the buy feature from the shoppingCart. And according to these, be able to adjust things like space reserved for the shopping cart and such.

* BQ: How many users, classified by semester and career, have an active account in the app in the last month? This is a type 4 questions, because vendors can use this information to segmentate their products or develop new strategies to increase their sales by targeting specific types of users in the app
***
**Done during Sprint 4**
* BQ: What are the most popular categories, for which other users have bought the most?. This is a type 2 question, because the user is the one that consumes the answer. This information gives value to the user by presenting them a way to look at products that he may be interested in basing it by the preferences of all the other users in the app.

### Eventual Connectivity Strategies:
* [[Martín's Eventual Connectivity]]
* [[Juan's Eventual Connectivity]]
* [[Samuel's Eventual Connectivity]]  

### Local Storage Strategies:
* [[Martín's Local Storage]]
* [[Juan's Local Storage]]
* [[Samuel's Local Storage]]

### Multi-threading Strategies:
* [[Martín's Multi-threading]]
* [[Juan's Multi-threading]]
* [[Samuel's Multi-threading]]

### Caching Strategies:
* [[Martín's Caching]]
* [[Juan's Caching]]
* [[Samuel's Caching]]  

### Implemented Views for Sprint 4:

* [[Martín's Views]]
* [[Juan's Views]]
* [[Samuel's Views]]  


***
# Group Competences:

## Ethics Video:
The video can be found on the following link: https://youtu.be/M7Oo5QCUjTE

## Note about issues and Milestones: All of the milestones for the sprint are found in the code repository. There are 4 milestones, one for each member and one that refers to group activities (such as documentation and or creating documents outside the kotlin repository) and that do not require pull request for their implementations. Please take this into account.

## List of Contributions:  

### Martín's contributions:
- Publish Product functionality
- Upload an image from memory to a bucket in Firebase
- Cache and persistence of Publish Product form
- Display recomended cateogories in Home screen
- Results for a recommended category Screen
- Persistence in RoomDB of Categories
- Caching products by category
- Protecting UploadImage and other part of the HomeScreen
### Samuel's contributions:
- Start a chat with a product owner
- Send messages on real time
- See al the active chats a user have
- Receive messages on real time
- See al the chat information
- See al the other persons information related to the product
- All the list chat view
- All the chat view
- All the information chat view

### Juan Felipe's contributions:
- Added profile for user With its views
- Password Recovery option
- Added image for user profile
- Editing user info 
- Added new info for the user
- UsuarioDTO created
- Use of Glide for profile image
- Recovery Password view-Edit user data view-Edit User image view

