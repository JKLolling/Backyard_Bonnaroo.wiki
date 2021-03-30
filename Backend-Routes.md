## Search Page
* Search for Shows:  GET _/api/search?arrive={date}&depart={date}&city={city}_
  * Returns a list containing show objects that match the criteria
* Reserve a spot at an upcoming show:  POST _/api/user/:userId/shows_
  * Returns the show object
## Users Profile
* Get User data:  GET _/api/user/:userId_
  * Returns an object containing the user's username, email, upcoming shows, past shows, and reviews
* Drop a reservation:  DELETE _/api/user/:userId_/shows
  * Returns the show that the user is no longer attending
## Band Profile
* Get Band data:  GET _/api/artist/:artistId_
  * Returns an object containing the artist's name, sample song, banner image, upcoming shows, past shows, and reviews
* Post a review:  POST _/api/artist/:artistId/reviews_
  * Returns a copy of the recently made review object