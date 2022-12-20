## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * [ ] I would like to be able to enter my firstname, lastname, email, username, and preferred password on a clearly laid out form.
    * [ ] I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * [ ] I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * [ ] So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * [ ] I would like to be able to enter my email and password on a clearly laid out form.
    * [ ] I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * [ ] I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * [ ] I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * [ ] I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Products

### View Products
* As a user, I want to be able to view the products listed on home page.
    * When I'm on the home page:
      * [ ] I can view all the product lists, so that I can easily access the product detail page.
        * so that I can choose the list I like for purchase.

* As a user, I want to be able to view the product details on the specific product page.
    * When I'm on the `/products/:id` page:
      * [ ] I can view details of the specific product, as well as the reviews made by other buyers.
        * so that I can add the product to my cart, but only logged in user can checkout.

* As a Logged in user, I can view all my listing products for sell.
    * When I'm on the `/shop-manager` page:
      * [ ] I can view all the products posted by myself.
        * so that I can edit the quantity and price of each product. 

### Create New Products 
* As a Logged in user, I can act as a seller and post new products.
    * When I'm on the `/new-product` page:
      * [ ] I can post new products with many details.
        * The new products will include product name, price, description, image, quantity.

### Edit Products 
* As a Logged in user, I can edit my own listing products.
    * When I'm on the `/shop-manager` page:
      * [ ] I can update the products listed by myself.
         * I can change the product name, price, description, image, quantity.

### Delete Products 
* As a Logged in user, I can remove the products listed by myself.
    * When I'm on the `/shop-manager` page:
      * [ ] I can remove the products listed by myself.
         

## Reviews

### View Reviews
* As a user, I want to be able to view all the reviews of the specific product on the product detail page.
    * When I'm on the `/products/:id` page:
      * [ ] I can view the stars and reviews made by other buyers.
         * so that I can get to know the buyer experience before I make a purchase.

* As a Logged in user, I can view all the reviews made by myself.
    * When I'm on the `/my-reviews` page:
      * [ ] I can view all my own reviews.

### Create Reviews
* As a Logged in user, and not the seller of the product, I can add a review to the product I bought.
    * When I'm on the `/products/:id` page:
      * [ ] I can leave my review with star and description of the product.

### Edit Reviews
* As a Logged in user, I can update my own reviews.
    * When I'm on the `/my-reviews` page:
      * [ ] I can update my own reviews with the star and description.

### Delete Reviews
* As a Logged in user, I can delete my own reviews.
    * When I'm on the `/my-reviews` page:
      * [ ] I can delete my own reviews.