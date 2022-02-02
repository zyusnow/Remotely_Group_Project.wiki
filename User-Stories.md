# User 

## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying products on main page.
      * So that I can easily log out to keep my information secure.

## Dashboard
* As a logged in user, I would be able to see my dashboard
  * As the seller,
    * I can view, create and make change on the products.
  * As the buyer,
    * I can view, create and make change on the products.
    * Bonus: I can view my previous orders that I made.
      

# Products
## View Products
* As a logged in or logged out user, I would like to be able to find all the products that are selling for me.

## Create Products
* As a logged in user, if I'm the seller, I would be able to create and sell products on my dashboard.
  * **When** I click the `create` button to create a new product,
    * **Then** I will be redirected to the `/products/create` api route, where I can fill out a form to create a new product.

## Edit Products
* As a logged in user, if I'm the seller, I would be able to edit my products on my dashboard.
  * **When** I click the `edit` button for a product,
    * **Then** I will be redirected to the `/product/:productId/edit` route.

## Delete Products
* As a logged in user, if I'm the seller, I would be able to delete my products on my dashboard.
  * **When** I click the `delete` button for a product,
    * **Then** the selected product will be deleted, and the contents of the `/users/:userId` route will be updated.

# Cart
## View Products in my Cart
* As a logged in user, I would like to be able to view the products saved in my cart
  * so I can track what i'm going to purchase

## Add Products to my Cart
* As a logged in user, I would like to be able to add to my cart
  * so I can track what i'm going to purchase
* As a logged in user, I would like to be able to select the quantity of this product

## Edit/Remove Products in my Cart
* As a logged in user, I would like to be able to edit the quantity of products saved in my cart
* As a logged in user, I would like to be able to remove any products saved in my cart that I don't want to purchase any more. 

# Comments
## View Comments
* As a logged in user, I should be able to see reviews for products on the product page
  * **Then** I can have a general idea which product is good to purchase

## Create Comments
* As a logged in user, I should be able to create reviews on the product page
  * **Then** I can share my experience with the product.

## Edit/Delete Comments
* As a logged in user, I should be able to edit/delete reviews on the product page when I need to

# Search
* As a logged in or logged out user, I would like to be able to search products via search bar
  * **Then** I can find products that I need more quickly


# Bonus: 
## Categories
* As a logged in or logged out user, I would like to be able to search products based on categories

## Orders
* As a logged in, I would like to be able to make an order via my cart
  * **Then** I can purchase products that I like.
* As a logged in, I would like to be able to view my previous order
  * **Then** I can track what I purchased in the past

