# From Sprint 3:
- The app has underneath it the cache configuration for firebase firestore DB. That takes around 100 MB of storage. When trying to retrieve queries to the database when there is no network connection, it loads previous query result that it stored. The proof of this configuration can be found in the class that extends the application class, in the onCreate, it declares the firebase firestore configuration.

# 

