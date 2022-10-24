## API Documentation

## USERS

`GET /api/users` 
* Returns the user information for all signed up users

`GET /api/users/:id`
* Returns the user information for a single user


## SESSION

`GET /api/session` 
* Returns the information for the current/logged in user

`POST /api/users`
* Signs up a new user and logs them in as the current user

`POST /api/session`
* Logs in a user with valid credentials 

`DELETE /api/session`
* Logs out the current session user


## SHOPS

`GET /api/shops`
* Returns all of the shops

`GET /api/shops/:shopId`
* Returns the details of a shop specified by its id

`POST /api/shops`
* Creates and returns a new shop

`PUT /api/shops/:shopId`
* Updates and returns an existing shop

`DELETE /api/shops/:shopId`
* Deletes an existing shop and all of it's corresponding items.


## ITEMS
  
`GET /api/items`
* Returns all relevant/filtered items 

`GET /api/items/:itemId`
* Returns the details of a item specified by its id

`POST /api/items`
* Creates and returns a new item

`PUT /api/items/:itemId`
* Updates and returns an existing item

`DELETE /api/items/:itemId`
* Deletes an existing item 


## CART ITEMS

`GET /api/cart_items`
* Returns all added items of a users cart

`POST /api/cart_items`
* Adds an item to the users cart

`PUT /api/cart_items/:item:Id`
* Updates the quantity of item(s) in the users cart

`DELETE /api/cart_items/:itemId`
* Deletes an existing cart item from the users cart


## Reviews 

`GET /api/reviews`
* Returns all reviews for current user

`GET /api/reviews/:reviewId`
* Returns the details of a review specified by its id

`POST /api/reviews`
* Creates and returns a review for an item

`PUT /api/reviews/review:id`
* Updates and returns an existing review belonging to current user

`DELETE /api/reviews/:reviewId`
* Deletes an existing review belonging to current user


## CATEGORIES

`GET /api/categories`
* Returns all available categories

`POST /api/categories`
* Creates a new category

`DELETE /api/categories/:categoryId`
* Deletes an existing category


## SEARCH

`GET /api/search??query=val`
* Searches what is in url and returns results