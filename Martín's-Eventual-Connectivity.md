# From the previous Sprint:  

For the Home screen, a query is done in order to display users on the app. This is always done online, when network connection is lost, a generic fallback is showed warning the user about the connectivity failure. This was done this way because caching the amount of users in the app doesn't really make sense since this number is expected to change constantly in a real setting. And because it functions as the first place where the app can notify the user that the connection was lost.

For the publish product screen, since this functionality and screen needs the connection to allow the correct publishing off a product. The screen is replaced by a generic fallback indicating the user that there is no network available.

At last, the cart has for the loading of its content. This strategy is hard to explain. From the detail screen, whose can be loaded either from online or cache, the information is then added to a object in memory for the UI and at the same time uploaded locally to roomDB. So, the add product to shopping cart is a online first. Meanwhile, the loading of objects in the cart, when opening the app is done always offline. At the same time, the user can remove objects from the cart with either connection or no connection. The removing objects from the cart removes it from the memory object and the database. Finally, the purchase button works but online only, due to it representing a transactiont that involves several parties, the safest way to work around it is to block the functionality.

# For Sprint 4:
