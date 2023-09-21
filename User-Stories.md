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
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page of Welp.
      * So that I can easily log out to keep my information secure.

## Welp

### Create Restaurants

* As a logged in user, I want to be able to create new restaurants.
  * When I'm on the `/restaurants/new` page:
    * I can create a new restaurant.
    * When creating a restaurant there will be an option to upload a photo with the creation of the restaurant.

### Viewing Restaurants

* As a logged in _or_ logged out user, I want to be able to view searched restaurants.
  * When I'm on the `/restaurants` page:
    * I can view the ten randomly selected restaurants registered in our website.

* As a logged in _or_ logged out user, I want to be able to view a specific Restaurant and its associated Reviews, Images, and Menu.
  * When I'm on the `/restaurants/:id` page:
    * I can view the content of the Restaurant, as well as the associated Reviews, Images, and Menu.

### Updating Restaurants

* As a logged in user, I want to be able to edit the restaurants I own by clicking an Edit button that only appears on the Restaurant page if the logged in user is the owner
  * When I'm on the `/restaurants/:id` page:
    * I can click "Edit" to make permanent changes to Restaurant I posted.

### Deleting Restaurants

* As a logged in user, I want to be able to delete the restaurants I own by clicking a delete button that only appears on the Restaurant page if the logged in user is the owner
  * When I'm on the `/restaurants/:id` page:
    * I can click "Delete" to permanently delete a Restaurant I own.


### Create Reviews

* As a logged in user, I want to be able to create new reviews for individual restaurants.
  * When I'm on the `/restaurant/:id/reviews` page:
    * I can create a new review for the restaurant.
    * When creating a review there will be an option to upload a photo with the creation of the review.


### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view reviews on selected restaurants.
  * When I'm on the `/restaurants/:id/reviews` page:
    * I can view the most recent reviews.

### Updating Reviews

* As a logged in user, I want to be able to edit the my reviews I own by clicking an Edit button that only appears on the review if the logged in user is the owner
  * When I'm on the `/restaurants/:id/reviews` page:
    * I can click "Edit" to make permanent changes to the review that I posted.

### Deleting Reviews

* As a logged in user, I want to be able to delete the reviews I own by clicking a delete button that only appears on the Restaurant page if the logged in user is the owner of the review.
  * When I'm on the `/restaurants/:id` page:
    * I can click "Delete" to permanently delete a Review I own.

### Creating Menus

* As a logged in restaurant owner I am able to create a menu 
  * When I'm on the '/restaurants/:id' page: 
    * I can click the create menu button and publish a menu for my restaurant

### Viewing Menus

* As a logged in _or_ logged out user I can view the full menu of any restaurant on Welp.
  * When I'm on the '/restaurants/:id' page: 
    * I can view the restaurants full menu

### Creating Images 

* A logged in user when viewing a restaurant will have an upload photo button to create unique images for the restaurant.
  * When I'm on the 'restaurants/:id' page:
    * There will be an 'upload photo' button for all logged-in users.

### Viewing Images

* Any user when viewing a restaurant can see all 'Welper's' uploaded photos of the restaurant.
  * When I'm on the 'restaurants/:id' page:  
   * There will be a 'view all' button for the restaurants' page for viewers to browse all the photos. 


  









