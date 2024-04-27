# Final Sprint Deliverable

## 1. Eventual Connectivity Solutions:  

### Feature:  

### Juan Eventual Connectivity solutions and explanation(Login, SignUp, and UserInfo):

To protect the Login, SignUp, and UserInfo views, an on-demand verification was performed with each corresponding button to check for internet access before attempting to execute the function assigned to the button. The views function normally even if they do not have internet, but they do not allow the user to use functions that require internet. Therefore, if the user wants to log in, the internet connection is checked first. If the user has any type of internet access, they are allowed to perform the function. If there is no internet available, the function the user wants to use will simply not run, and a toast message will appear on the screen informing the user that there is no internet connectivity. The types of internet checked are three: the first is WiFi, which is one of the most conventional; the second is the use of mobile data; and the last, which is less common in mobile phones, is the use of Ethernet, but there is always a possibility that the user might use it, so it is also checked. If any of these three are functioning, the button's function will be allowed to run. Being an on-demand protection allows saving resources by not having a listener constantly checking in the view if there is internet. However, it is possible to use this type of protection since the view does not require constant internet connection; it is only needed at specific times. The buttons specifically protected are: in the login view, the Sign In button; in the Sign Up view, the Sign Up button; and in the Info view, the Save button.


## 2. List of Functionalities Implemented for the sprint:  


# Group Competences:  

## Ethics Video: 
The video can be found on the following link:  

## List of Contributions  

### Martín's contributions:
* smth

### Samuel's contributions:
* smth

### Juan Felipe's contributions:

-Creation of the bucket for the post Items.

-Creation of button for displaying images of the galery.

-Creation of button for Uploading displayed images to the buckets

-Local Storage of the images captured with camera.

-Protection of eventual connectivity for the Login,SignUp and UserInfo views.

-Creation of the view for UserInfo.

-Creation of all the user info Functionality.

-Creation of new collection for users information and also added more fields and a new dto named UduarioDTO.
