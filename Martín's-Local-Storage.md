# From Sprint 3:
- A roomDB database was used in order to persist the contents of the shoppingCart. So that if the user closes the app while having products in the shoppingCart, the next time he opens the application the selected products are there.
- SharedPreferences where used in order to store a float value, that represents how hard the user must shake the device to navigate from home to the publish item screen.

# For Sprint 4:
- Once again, SharedPreferences where used to persist information. In this case, it was used to persist the information for an unpublished item in the publish item screen. So that if the user closes the app while publishing an item. This information is still there after re-opening the app
- The roomDB was extended to include recomended categories for products. This is also a BQ type 2. It stores the last result of a query to the backend, and shows it in the home screen.