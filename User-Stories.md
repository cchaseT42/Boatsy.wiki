# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in as a demo user to demo the site's functionality.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.


## Sell

### Sell a Product
* As a logged in user, I want to be able to put creations up for sale.
  * When I'm on the '/sell' page:
    * I can put products I've made up for sale.

### Viewing products for Sale
* As any user, I want to be able to view products
  * When I'm on the '/' page:
    *I can view products that other users have put up for sale.
      * So that I can browse and find products that I like.

* As any user, I want to be able to view a specific item with its price and associated media.
  * When I'm on the '/products/:id' page:
    * I can view the item, its price, the user selling it, and associated media.
      * So that I can have a more detailed look at the item and its creator.

### Updating Products

* As a logged in user, I want to be able to edit my products by clicking an edit button on the item's page.
  * When I'm on the '/products/:id' or '/users/:id/products' pages:
    * I can click "Edit" to make changes to products I am selling.
      * So that I can keep my listing information up to date or fix mistakes.

### Deleting an Item

* As a logged in user, I want to be able to delete my products by clicking a delete button associated with my item.
  * When I'm on the, '/products/:id' page:
    * I can click "Delete" to permanently delete an item I have put up for sale.
      * So when I run out of stock or choose to stop selling the item, I can remove it from sale.

## Orders
### Add Item to Cart
* As a logged in user, I want to be able to add products to my cart.
  * When I'm on the '/products/:id' page:
    * I can click "Add to Cart" to add an item to my shopping cart.
      * So that I can have the item ready for purchase when I am ready.

### View Cart

* As a logged in user, I want to be able to see products in my cart.
  * When I'm on the '/my-cart' page:
    * I can see the products added to my cart in a list with the total price of all products displayed.
      * So that I can see all that I intend to buy and the total cost of the purchase

### Edit Cart

*As a logged in user, I want to be able to edit the quantity of specific products in my cart.
  * When I'm on the '/my-cart' page:
    * I can use an edit button to edit the quantity of a product in my cart.
      * So that I can add or remove an amount of products from my cart.


### Deleting products from my Cart

* As a logged in user, I want to be able to delete products from my cart by clicking a delete button next to the item.
  * When I'm on the '/my-cart' page:
    * I can click "Remove" to remove an item from my cart.
      * So that I can remove products I no longer wish to buy.