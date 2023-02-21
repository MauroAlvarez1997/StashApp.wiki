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
    * I would like the website to log me in upon successful completion of the sign-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-in form:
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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Payment Method

### Create Payment Method

* As a logged in user, I want to be able to add new Payment Methods.
  * When I'm on the `/payment-method` page:
    * I can fill out and create a new patent method form.
      * So that I can get ‘funds’ from.

### Viewing Payment Method

* As a logged in user, I want to be able to view my Payment Methods.
  * When I'm on the `/payment-method` page:
    * I can view my Payment Methods.
      * So that I can read and see the Payment Methods I have registered.

* As a logged in user, I want to be able to view a specificPayment Methods.
  * When I'm on the `/payment-method/:id` page:
    * I can view the content of the Payment Method.

### Updating Payment Method

* As a logged in user, I want to be able to edit my Payment Methods by clicking an Edit button.
  * When I'm on the `/payment-method/:id` page:
    * I can click "Edit" to make permanent changes to Payment Method I have created.
      * So that I can fix any errors I make in my Payment Method.

### Deleting Payment Method

* As a logged in user, I want to be able to delete my Payment Methods by clicking a Delete button associated with the Payment Method.
  * When I'm on the `/payment-method/:id` page:
    * I can click "Delete" to permanently delete a Payment Method I have posted.
      * So that when a Payment Method has expired or gone bad, it can be taken off my account.




## Money Transaction

### Create Transaction

* As a logged in user, I want to be able to start a transaction.
  * When click on the ‘NEW’ button:
    * I can fill out and create a new patent form.
      * So that I can send money.

### Viewing Transactions

* As a logged in user, I want to be able to view my transactions.
  * When I'm on the `/activity` page:
    * I can view my transactions.
      * So that I can read and see the transactions I have been a part of.

* As a logged in user, I want to be able to view a specific transaction.
  * When I'm on the `/transaction` page:
    * I can view the content of the transaction.

### Updating Transaction

* As a logged in user, I want to be able to edit my transaction by clicking an Edit button.
  * When I'm on the `/activity/:id` page:
    * I can click "Edit" to make permanent changes to transaction I have created.
      * So that I can fix any errors I make in my created transaction.

### Deleting Transaction

* As a logged in user, I want to be able to delete my transaction by clicking a Delete button associated with the transaction.
  * When I'm on the `/activity/:id` page:
    * I can click "Cancel" to permanently delete a transaction I have created.
      * So that I can cancel a transaction when it needs to be stopped.
