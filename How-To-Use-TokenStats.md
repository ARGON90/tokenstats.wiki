# How-To

Token Stats allows users to keep track of their cryptocurrency holdings. To get started, head over to the [homepage](https://argon90-token-stats.herokuapp.com/tokens).

## The Splash Page

### The homepage presents three options to a user: Sign in as a Demo User, Sign up, or Login.

![image](https://user-images.githubusercontent.com/54010874/194219120-5e9aebc7-96fb-42e9-b894-369c9b6eea14.png)

* Demo-User: clicking the Demo User button automatically logs a user into the site with pre-made profile.
* Sign Up: a user can create their own profile by clicking the sign-in button
* Login: If a user has created a profile previously, entering in the email and password of the profile will log the user in.

## User Home Page

### A logged in user can view total holdings

![image](https://user-images.githubusercontent.com/54010874/194219531-7832e756-d86d-42e3-b22d-c5e9cd75a2b8.png)

* All Assets: "All Assets" is pre-selected in the sidebar upon login.
   * When All Assets is selected, the sum of a user's holdings is calculated at the top of the page, as well as the change in those holdings
   * The user's cumulative holdings are itemized by token under the "holdings" tab.
   * The user's cumulative trades are itemized under the "trades" tab


## Portfolios

### A logged in user can create a portfolio and view holdings and trades related to that portfolio

![image](https://user-images.githubusercontent.com/54010874/194220705-fdd05917-c616-489d-ad69-938b7398a5a1.png)
  
* Create a Portfolio: This allows new portfolio creation. Each portfolio can have many trades.
   * A user can edit or delete a portfolio using the grey icons next to each portfolio name

## Transactions // Trades

### A logged in user may add a transaction to increase or decrease their holdings of a given token

![image](https://user-images.githubusercontent.com/54010874/194220983-995ff414-1994-4e8b-9262-82a4e56a7189.png)

* Adding a transaction: Adding a transaction requires the completion of a form.
   * A user can search for a token in the Token Selection Input. Currently, TokenStats only supports the top 43 cryptocurrencies.
   * Transactions must belong to a user's portfolio. Please create a portfolio before adding a transaction.
   * A user is prompted to select whether a transaction is a 'buy' or 'sell'. Users may not sell tokens if they have no balance of that token.
   * Once a token is selected, the user's current holdings of that token is displayed as a placeholder in the 'amount' input field.
   * Once a token is selected, the token's current price is displayed in the 'price input field
   
### Viewing Trades Information: Itemized transaction information can be found under the 'trades' tab. 

![image](https://user-images.githubusercontent.com/54010874/194221842-08437757-f564-4fe2-afd7-db0098949c01.png)

* Total profit and loss of all trades is displayed at the bottom of the trades page. 
   * Selecting a portfolio by name on the left panel will show only trades related to that portfolio
   * Selecting "All Assets" on the sidebar displays trades of all portfolios.

## Signing Out

## The Navigation Bar allows users to sign out, and return to the splash page via the "Sign Out" button on the top-right of the screen

![image](https://user-images.githubusercontent.com/54010874/194222096-2b0a9cd3-8e7d-4f5f-8dc8-234ebc650cf1.png)




