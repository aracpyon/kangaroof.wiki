# HTML 
* GET/ StaticPagesController#root

# API Endpoints
##  ```users```
* ```GET/api/user/:userId``` - returns the user information. If guest, bookings and profile; if host, list of spots and booking situation
* ```POST/api/users``` - sign up

## ```session``` 
* ```POST/api/session``` - log in
* ```DELETE/api/session``` - log out

## spots
* ```GET/api/spots``` - returns current list of spots
* ```GET/api/spots/:id``` - returns spot profile
* ```POST/api/spots``` - create spot (form)(bonus)
* ```DELTE/api/spot/:id``` - delete spot(bonus)

## reviews
* ```GET/api/spots/:spot_id/reviews``` - returns all the reviews of the place (displays on spot profile
* ```POST/api/spots/:spot_id``` - creates review
* ```DELETE/api/spots/:spot_id/reviews/:review_id``` - delete a review

 
