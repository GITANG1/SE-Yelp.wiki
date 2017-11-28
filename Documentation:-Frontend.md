# Front-end Features and usage
## Home Page
1. **Searching Based on Geolocation**

The home page asks user for location and when the user allows location it uses Google Maps API to get the city. This autofills the search box for location. The user can keep the search box blank if he needs all the restaurants in that location or enter a search string for a restaurant. This will return restaurant list based on the search criterion.

![Geolocation](https://github.com/GITANG1/SE-Yelp/blob/master/gifs/1.gif)


2. **Searching based on location suggestions**

If the user blocks the Geolocation request then the user has to fill the search detials. The user gets suggestions on the basis of the search string he types. These suggestions are loaded from the database. Suggestions are provided for both: Restaurant name and Location.

![GeolocationBlock](https://github.com/GITANG1/SE-Yelp/blob/master/gifs/2.gif)

3. **Searching using Quick Searches**

The Home page provides a quick search feature. Based on which tag the user clicks corresponding results are show to the user. In this case the user does not need to type enter the search string for restaurant. Location can be either Geolocation or can be a entered string by the user

![searchbytags](https://github.com/GITANG1/SE-Yelp/blob/master/gifs/3.gif)

## Restaurant Page
1. **Selecting a Restaurant to view its details**

When the user selects a particular Restaurant he is redirected to the Restaurant page where-in the user can view and interact with restaurant specific details, for instance: view the restaurant menu, check-in, write a review. If the user is not logged in, the check-in button is unavailable and the "Write a Review" button is disabled.

![restaurant page](https://github.com/GITANG1/SE-Yelp/blob/master/gifs/4.gif) 

if the User is not logged-in the "Write a Review" button is disabled and asks the user to login

![write a review](https://github.com/GITANG1/SE-Yelp/blob/master/gifs/5.gif) 


## Registration Page
1. **Registering a new user**

The Registration page allows a user to register so that the user can check-in and Write Reviews for restaurants.
Registration Fields required are:

* Name(Name of the User)
* Username(Desired Username the user Wants)
* Email(Email id of the user)
* Password(Password that user wants to set)

![Registration](https://github.com/GITANG1/SE-Yelp/blob/master/gifs/6.gif)
