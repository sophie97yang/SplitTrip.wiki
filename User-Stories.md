## Sign Up
* As an unregistered user, I want to create an account via the sign-up page.
 * On the signup page, 
   * I should be able to enter my name, email, and password.
   * The website should log me in upon successful signup and take me to the landing page.
   * If I enter invalid data,
       * The website should inform me and repopulate the form with validation errors.
       * So that I can try again without needing to refill forms I entered valid data into.
   * I should have the option to login if I already have an account.
* As an authenticated User, I should not be able to access the signup page. I should be redirected to the home page if I try to access.

## Login:
* As a registered but unauthenticated user, I should be able to log in via the sign-in page or modal.
  * On the login page,
    * I should be able to enter my email and password.
    * The website should log me in upon successful login and direct me to the home page "/".
  * If invalid data is entered, 
    * The website should inform me and repopulate the form with validation errors for either no match, or incorrect email, so that I can try again without needing to refill forms I entered valid data into.
       * If I have an email, it should inform me that they recognize my name and see my account by welcoming me. They should inform me that my password is wrong 
       * If I don't have an email that's recognizable, it should inform me that the email is invalid and prompt me to try again or ask if I want to sign up.
* As an authenticated User, I should not be able to access the login page. I should be redirected to the home page if I try to access.
* As an unauthenticated User, I should be able to login as a demo user.

## Feature 1: Trips - FULL CRUD
* As an authenticated user, I should be able to view all trips, view trip details, and update a trip.
  * These include trips that I have created or that I have been invited to join.
* As an authenticated user, I should be able to create a trip.
* As an authenticated user, I should only be able to delete a trip that I have created.
* As an unauthenticated user, I should be able to view public trips? If I try to create,update,delete a trip, I will be redirected to the login page.

## Feature 2: Expenses - FULL CRUD
* As an authenticated user, I should be able to view all of my expenses that I've accumulated throughout all of my trips.
  * This includes trips that I have created or have been invited to join. 
  * BONUS: I should be able to settle all of my expenses accumulated for all of my trips at once. 
* As an authenticated user, I should be able to view all expenses of a specific trip. 
  * This includes trips that I have created or have been invited to join. 
* As an authenticated user, I should be able to view expense details of a specific expense. 
  * This includes expenses that I have created or have been included in, or are included in the trip that I have created/been invited to join
* As an authenticated user, I should be able to create an expense for a trip. 
  * This includes trips that I have created or have been invited to join. 
* As an authenticated user, I should be able to update expense details and delete expenses.
  * This includes expenses that I have created or have been included in, or are included in the trip that I have created/been invited to join.
* As an authenticated user, I should be able to view transactions made my myself or others made.
  * This includes expenses that I have created or have been included in, or are included in the trip that I have created/been invited to join.
* As an authenticated user, I should be able to view the trip balance and what all group members owe,get,back and if they are settled up in the trip
* An unauthenticated user or a user that is not involved in the trip should NOT be able to access any routes that involve expenses. I will be redirected to the login page.

## Feature 3 - Itinerary - Partial CRUD
* As an authenticated user, I am able to create an itinerary for my trips. 
   * This includes trips that I have created or have been invited to join. 
* As an authenticated user, I am able to view all itineraries created for my trips. 
* As an authenticated user, I am able to perform an action (book) & expense any of the itineraries created for my trips. 
* An unauthenticated user or a user that is not involved in the trip should not be able to access any routes that involve itineraries. I will be redirected to the login page.

## Feature 4 - Bookings(Hotels,Restaurants,Things To Do) - Partial CRUD
* As an authenticated user, I am able to view possible bookings for places that are near my upcoming trips or all possible bookings.
   * This includes trips that I have created or have been invited to join. 
* As an authenticated user, I am able to add the booking as an itinerary to my trips. 
* An unauthenticated user should be able to view any possible bookings available. I should not be able to do anything with the bookings (i.e. add it as an itinerary to a trip, perform the booking). I should be redirected to the login page if I try to access those routes.