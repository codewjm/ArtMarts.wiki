| CRUD Features |  Shops     | Items   |  Reviews  | Cart Items | Categories | Search/Filter |
| ------------- |:----------:|:-------:|:---------:|:----------:|:----------:|:-------------:|
| CREATE        |      *     |    *    |     *     |      *     |     *      |     *         |
| READ          |      *     |    *    |     *     |      *     |     *      |     *         |
| UPDATE        |      *     |    *    |     *     |      *     |            |               |
| DELETE        |      *     |    *    |     *     |      *     |     *      |               |

---

# MVP Features

### User Authentication: 
* New users can create an account from any page the application grants them access to.
* New users can bypass account creation and log in with a demo account via the "Demo User" log-in option.
* Existing users can log in to their accounts upon submission of an authenticated username and password combination.
* Logged-in users can access features reserved solely for logged-in users.
* Logged-in users can logout of their account from any page on the application, whereupon the user will be redirected to the Splash Page with revoked access to features reserved solely for logged-in users.
---

### Shops:
* [ CREATE ] : Logged-in users can create Shops.
* [ READ ] : Users can view all Shops as well as each Shops' individual detail page. 
* [ Update ] : Logged-in users can update the details of any Shop belonging to their account. 
* [ Delete ] : Logged-in Users can delete any Shop belonging to their account.
---

### Items:
* [ CREATE ] : Logged-in users can create items for Shops belonging to their account.
* [ READ ] : Users can view the items of any listed shop.
* [ Update ] : Logged-in users can update any items created/posted from their account.
* [ DELETE ] : Logged-in users can delete any items belonging to a shop created/posted from their account.
---

# Future Features

### Reviews:
* [ CREATE ] : Logged-in users can create reviews for items (NOTE: limit 1 review per listed item). 
* Users cannot create reviews for listed items belonging to their account.
* [ READ ] : Users can view all reviews for an item when viewing an item's individual detail page. 
* [ Update ] : Logged-in users can update any item review created/posted from their account. 
* [ Delete ] : Logged-in users can delete any item review created/posted from their account.
---

### Cart Items:
* [ CREATE ] : Logged-in users can add any item to their cart.
* [ READ ] : Logged-in users can view the items they have added to their cart.
* [ Update ] : Logged-in users can update the quantity of any item residing/added to their cart.
* [ DELETE ] : Logged-in users can delete any items residing in their cart.
--- 

### Categories:
* [ CREATE ] : Users can create an item category and add tag items with it.
* [ READ ] : Users can view all item categories.
* [ DELETE ] : Logged-in users can delete any category from an item belonging to their Shop/account.
---

### Search / Filter:
* [ CREATE ] : Users can search for shops by shop name and items by item name and tagged category.
* [ READ ] : Users can view all search results returned from their search/filtered search.

