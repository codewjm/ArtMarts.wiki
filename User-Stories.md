## User Authentication:

_Sign Up_
- As a new user on the site, I want to be able to sign up and have an account. 
- When I'm on the /signup page:
  - I want to enter my information on the website's sign up form and choose a username and password.
  - This is to access the site's full functionality .
- When I attempt to sign up using invalid data:
  - I want the form page to alert me of which fields contained errors/incorrect data.
  - I want the site to store my data so that I may re-enter valid data.

_Log in_
- I want to be able to log into the site via credentials made on the sign up page via a log-in form.
 - When I'm on the /login page:
   - I want to enter my credentials on a login form.
- When I enter invalid data on the signup form:
  - I want the site to alert me of which fields contained errors/invalid data.

_Demo User_
- As a new user on the site, I would like a button to simulate the sign up process to allow me to view the functionality and features of the site without an account.

_Log Out_
- As an authenticated user, I want to log out using a logout button on the navigation bar.

## Shops:

_Create Shops:_

- As a logged in user, I want to be able to create a new shop on the website. The shop name and description will be available for users to input.

_View Shops:_

- While on the /shops/:shopsId page, I want to be able to see any items on the shop page. 

_Update Shops:_

- I want to be able to update the shops information such as the shop name and description.
- Only a user who owns the shop will see the update functionality on the /shops/:shopId page.

_Delete Shops:_

- I want to be able to delete shops from the website via the /shops/:shopId page.
- Only a user who owns the shop will see the delete functionality on the /shops/:shopId page.

## Reviews:

_Create Review:_
- As an authenticated user, I want to be able to post a review of an item.
- While on the /reviews page, I want to be able to give a rating and review of an item. 

_Viewing Reviews:_
- Any user (logged in or unauthenticated) can view an item's reviews on the /items/:itemId. 

_Updating Reviews:_
- As the author of a review, I want to be able to update my review of an item from the /items/ItemId page. 
- As a user who did not write the review, I want to hide the update form. 

_Deleting Reviews:_
- As the author of a review I want to be able to delete my review of an item from the /items/ItemId page .
- As a user who did not write the review, I want to hide the delete functionality. 

## Items

_Create Item:_

- As a Logged-in user I want to create an item to list from my shop.

_Viewing Items:_

- As a Logged-in user I want to view the available items of any shop, regardless of login.

_Update Items:_

- As a Logged-in user I want to update an item to list from my shop.

_Delete Item:_

- As a Logged-in user I want to delete the items from /items/itemId page if it bleongs to my shop and account.
(Only a user who owns the shop will see the delete for an item on the /items/itemId page)


### User Stories Coming Soon 
* Cart Items
* Categories