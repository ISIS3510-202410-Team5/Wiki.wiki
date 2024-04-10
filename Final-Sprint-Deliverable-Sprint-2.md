# Final Sprint 2 Deliverable  

## 1. Business Questions  
The business questions implemented in this sprint are the following
### BQ1 Show available products to buy near the user
"¿What are the closest products to a specific location?"
Type: Type 2  
Justification: This is a type 2 question, because the user searches in the app for products available. In turn, the system should query products arround the user and then, update the content of Product List view to show said available products.  

### BQ2 Show other students that have found resources in the app
Type: Type 2  
Justification: This is shown to the user with the objective of giving a sense of security. To assure the user that, just like N number of students have solved their academic resource problem, the user will find what they need for their study.

### BQ3: Enhanced User Experience through In-App Photo Capture

Type: Type 2

Justification: By enabling users to capture photos within the app, it enhances the user experience by streamlining the process of adding visual content. This feature simplifies the task for users, allowing them to seamlessly incorporate images into their interactions within the app.

### BQ4 Show the most trending products to the user

Type: Type 2  

Justification: This is a type 2 question, because the user can see the products that most of the students in the university are buying. This can be useful for the user, as he can access the needed resource faster.
  
## 2. Analytics Pipeline Design  
Description and diagrams of Analytics Pipeline, Access to this page:

[Analytic Pipeline Design](https://github.com/ISIS3510-202410-Team5/Wiki/wiki/Analytic-Pipeline-Design)
  
## 3. Architectural Design of the app  
Since there are two subgroups that make the same app with diferent technologies, the next section is going to separated by devices that are going to be used by the group.  
### Kotlin Group  
[[Kotlin Arquitecture]]
  
### Flutter Group  
[[Flutter Arquitecture]]
  
## 4. List of Implemented features  
The list of implemented features is the following:  

### Kotlin  
* Navigation between screens
* Login 
* Signup
* Access Firebase Firestore to get available products around you
* Use of Accelerometer sensors to navigate from the Home screen to Publish screen
* Use of light sensor to detect when a photo is too dark to be taken.

### Flutter  
* Navigation between screens
* Login 
* Sign up
* Search between products.
* To display the most trending products.
* Access Firebase Firestore to get available products around you
* The use of Accelerometer sensors through the ShakeDetector Plugin, to navigate from any screen to the Publish screen.

  
# Group Competences:

## Ethics Component:
The video containing the ethics component of the sprint is found in the following link:  https://youtu.be/ehbnWCXVu3g  
## Contribution Declaration:  
### Cristian´s Contributions:
* Login and register views in flutter
* User authentication in flutter
* FireStore database connection in flutter
* Architecture Facade explanation and diagram

### Juan´s Contributions:
* Implementation of Login, Sign Up and take a picture views.
* Implementation of a Light sensor (Used Before the function take a picture,CAS)
* Implementation of a Authentication
* Implementation of Camera Sensor

### Samuel´s Contributions:
* Implementation of list of products.
* Implementation of a smart feature(filter using the gps):
* Implementation of all the firestore and use of the database(firestore) kotlin
* Implementation of Location Sensor
* Creation of the database
* Definition and explanation of design pattern
### Martín´s Contributions:
* Implementation of Home, ShoppingCart, and Publish views/screens
* Implementation of a feature that access sensor (Shake the device from home to navigate to Publish view)
* Implementation of a type 2 BQ
* Implementation of navigation logic
* Graph for kotlin arquitecture
### Santiago´s Contributions:
* Implementation of Home, Search, and DetailProduct views/screens.
* Implementation of a type 2 BQ.
* Implementation of navigation logic.
* Implementation of a feature that access sensor (Shake the device from any view to navigate to Publish view)
* Implementation of camera feature in publish view

### Luimarco´s Contributions:
* Implementation of the the Car View