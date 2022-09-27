# User Stories

## Users

### Sign Up

* As a new user, I want to sign up for TokenStats using a signup form so that I can access user features on TokenStats.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and password into a form.
    * I want to be signed in and and redirected after successful completion of the sign-up form.
  * When I enter invalid data, I want the form clearly display errors.

### Log in

* As an existing user, I want to log in for TokenStats using a login form so that I can access user features on TokenStats.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username, and password into a form.
    * I want to be logged in and redirected after successful completion of the login form.
  * When I enter invalid data I want the form to clearly display errors.

### Demo User

* As a new user, I want to log in as a demo user for TokenStats using a demo user button so that I can access user features on TokenStats easily.
  * When I'm on the `/signup` page:
    * I would like a link saying "login as demo" to redirect me to the user's home page.
  * When I'm on the `/login` page:
    * I would like to be able to click the "login as demo" button and log in as a predetermined demo user.

### Log Out

* As a logged in user, I want to log out via a log out button in the dropdown from the user icon in the nav bar.
  * I want to be able to do this on any page and be redirected to the site home page.

## Portfolio

### Create a Portfolio
* As a logged in user, I want to be able to create a new Portfolio.
  * When I’m on the `/new-portfolio` page:
    * I can fill out and submit a form with details of a new Portfolio so that I can add tokens and trades to it. 

### View Portfolio
* As a logged in user, I want to be able to view all of my portfolios. 
  * When I’m on the `/portfolios` page:
    * I can view all of the portfolios that I've created so that I can see view price information regarding those portfolios. 

* As a logged in user, I want to be able to view the details of a specific Portfolio. 
  * When I’m on the `/portfolios/:portfolio_id` page:
    * I can view the total value, specific token price information, and daily changes of the Portfolio so that I can better keep track of my digital assets

### Update Portfolio
* As a logged in user, I want to be able to edit my Portfolio. 
  * When I’m on the `/portfolios/:portfolio_id` page:
    * I can click an “Edit” button associated with the Portfolio to make and save changes so that I can edit my Portfolio name or Tokens in my portfolio. 

### Delete Portfolio
* As a logged in user, I want to be able to delete my Portfolio. 
  * When I’m on the `/portfolios` page:
    * I can click a “Delete” button associated with the specific Portfolio to remove it from the site's database. 

## Trades

### Create a Trade

* As a logged in user I would like to be able to record I trade that I have made.
   * When I am on the `/portfolios/:portfolio_id/trades` page I would like to be able to record a Trade
   * I can only leave one review per book.

### View existing trades

* As a user I would like to be able to see my trades so that I can keep track of my trading activity.
   * When I am on the `/portfolios/:portfolio_id/trades` page I would like to be able see all of the trades for that portfolio.


### Edit a Trade

* As a logged in user I would like to be able to edit a trade I have done so that it will be updated to accurately reflect current information.
   * When I am on the `/portfolios/:portfolio_id/trades` page I would like to be able to edit my review.


### Delete a Trade

* As a logged in user I would like to be able to delete a trade so that it will be gone from the list of trades for that portfolio.
   * When I am on the `/portfolios/:portfolio_id/trades` page I would like to be able to delete my trade.



## Tokens 

### View Tokens 
* As a logged in user, I want to be able to view all Tokens, so that I can view information related to them
  * When I'm on the `/tokens` page:
    * I can view all the tokens listed on the TokenStats website. 
    * I can also click on the name of a Token to be redirected to the specified Token page.

## Real-Time Price Updates

### View Up-to-Date Price Information
* As a logged in user, I want to be able to easily refresh price information, so that I have current financial information
  * When I'm on any page of the website:
    * I can easily access a 'refresh' button that will update the prices


## Search

### Get Search Results

* As a user, I would like to be able to search TokenStats for tokens so that I can easily find certain tokens.
   * When I am on any page of the website, I can access the search bar at the top of the page.
   * The result of my search will return a list of tokens associated with my search terms.

