# Welcome to the Pantsy wiki!

## Features 
Products (full)
Reviews (partial)
Orders (full)
Search (partial)


# User Stories
## Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the `/signup` page:
I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

## Log in

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the log-in form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-in form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

## Demo User

As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on the `/login` page:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
I can log out of my account and be redirected to the home page displaying the products already there.
So that I can easily log out to keep my information secure.
While logged out I can still view listings, see comments/reviews, can still add to cart but can’t purchase in checkout unless the user is logged in.
 
## Shopping Cart

Any user should be able to add items to the shopping cart, to checkout user need to login
Users will be able to see the total price of all the items that they have added to the cart
Users will be able to edit quantities of items in the cart
Users will be able to remove items from the cart
Once user has completed checkout, they will get an order confirmation

## List items for Sale

Registered users will be able to list Pants for sale
Registered users will be able to edit the listing for the item that they listed.
Registered users will be able to delete their listing if they choose to
Users will set a quantity of items in inventory they have for sale

## Reviews

Items listed for sale will have reviews from other users posted
A user needs to register or log in to create a review
A user can delete a review they posted
User that is listing the item for sale cannot post or delete reviews for the item for sale

## Search

Search feature is available sitewide to any user,
Search will display results for items upon lookup
If item does not exist, users will see a Item Not Listed message
If item does exits, users will see a list of all items that match description

—--------------------------------------------------------------------------------------------------------------------------- 

# API ROUTES

PantsyReviews (Partial CRUD)

A logged in user may create a review (not on there own listing) without causing a refresh/redirect.
POST /api/product/:id/reviews
A user, whether logged in or not, can still view their recent reviews that they made on a listing.
GET /api/reviews/current
A user whether logged in or not, can review all reviews that belongs to the listing specified by id
GET /api/product/:id/reviews
A logged in user may delete one of their own reviews that they see a listing without causing a refresh/redirect (only re-render).
DELETE /api/reviews/:id

Listing (FULL CRUD)
A logged in user can create/post a listing (create/post listing)
POST /api/listings
A user whether logged in or not can still view the individual listings (individual listing)
GET /api/listings/:listingId
A user whether logged in or not call still view ALL the listings (all listing)
GET /api/listings
A user ONLY when logged in can edit their user only (edit listing)
PUT /api/listings/:listingId
A logged in user may delete one of their own listing that they see a listing without causing a refresh (only redirect to home page).
DELETE /api/listing/:id




```
Orders (yellow = need to include) DB!!!
Logged in user can post their cart if items in stock
POST /api/order
User can view their previous orders
GET /api/order/current
Note: could set this up in a user profile section instead and change this route
User can edit their order if it has not shipped
PUT /api/order/:id
User can Cancel their order if it has not shipped
DELETE /api/order/:id
```

Shopping Cart (FULL CRUD) STATE!!!!
A logged in user can create/post a product so it shows in the shopping cart.
POST /api/order
Same post route as Orders post table
A logged in user can see what is in there shopping cart (whether logged in or not)
GET /cart
Note: omit individual cart page for a modal, can implement if time permits
Note: when a user is logged off as they are looking in their shopping cart they CAN'T checkout and purchase the order.
A user logged in can view their product (redirect to listing page), change quantity and can remove the product they don’t want to buy without a refresh/redirect to home page (just re-render). 

A logged in user can remove the product they don’t want in there cart without a refresh/redirect to home page


Search (type of categories for pants, Partial CRUD)
A user can search for specific type of pants like categories
GET /api/searchPants
A user logged in can create/post a search listing 
POST /api/searchPants 
searching / filtering maybe can edit/delete? 
PUT or DELETE?


User-facing routes (Frontend)

/ 
Log in model
This model displays a log in form
GET /login
POST /login
Add Demo User button under the log in form model. 

/ 
This model displays a signup form.
Sign up model
GET /signup
POST /signup




/ 
This page displays the home page of pantsy, as well as a navigation bar with login/signup or logout buttons.

/pantsy/:id
This page displays individual pantsy categories with associated PantsyReviews, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Pants, this page also displays an update and delete button (only if the user owns it). Logged in users can write comments and add to cart in the pantsy Page. The logged in owners of those reviews can update or delete them.

GET /pants/:id
POST /pants/:id/
DELETE /pants/:id/
POST /pants/:id/PantsyReviews
DELETE /pants/:id/PantsyReviews



/shoppingcart
This page displays the shopping cart when there is a product in there to order for checkout (only when user is logged in) and when user is logged out it should just say “Sign in to proceed to checkout” If no product, then cart will show empty with a link back to home page.





```js
Store =  {
  Session: {User Object},

  Cart: {
    session: {sessionData}
},

  Products: {
//Use Listings slice when on search or landing page
	Listings: {
       [productId]: {
         productData,
   },
  optionalOrderedList: [],
  },
//Use Listing slice when on individual product page
     Listing: {
       productData,
       ProductImages: [imagesData],
       User: {
	     sellerData,
	    },
    },
  },
	
  Reviews: {
//Use product slice when on product page
Product: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
//Use user slice when/if looking at logged-in user reviews
  		User: {
            [reviewId]: {
 			reviewData,
			User: {
			  userData,
		     },
			Product: {
                 productData,
               },
               ReviewImages: [imagesData]
              },
			optionalOrderedList: [],
  },
},
```


![image](https://user-images.githubusercontent.com/107887726/224124255-49959b5b-347b-4f59-b660-a9c2db9d120b.png)
