# From Sprint 3:
- The app has underneath it the cache configuration for firebase firestore DB. That takes around 100 MB of storage. When trying to retrieve queries to the database when there is no network connection, it loads previous query result that it stored. The proof of this configuration can be found in the class that extends the application class, in the onCreate, it declares the firebase firestore configuration.

# For Sprint 4:
- The app uses 2 different memory friendly data structures to cache the information of functionalities. In the Publish Item Screen, the information of product Title, product Price and product Category, and the url to the uploaded image in case that an image was uploaded, are stored in an sparseArray when changed. Since the fields in which it must be written are known, the access to sparseArray and the product information can be done easly.
- The other cache strategy consists in caching the results of queries for products of one category. This is done in a ArrayMap, in which the key is the name of the category that is being searched, and the value a list of products that fall under said category.  

