# Frontend Routes

## component file tree

* /frontend
   * /components
      * Root.jsx
      * App.jsx
      * users
      * /nav
      * /main
         * search 
         * photowall 
      * /session
        * /login
           * login_container
           * login_form
        * /signup
           * signup_container
           * signup_form
      * /spot
         * spot profile
         * calendar
         * reviews
    
## component structure

* Root 
  * App
    * NavBar
       * dropdown
    * (main components)
    * Footer

## main component routes

* /
  * Home index
* /login
  * SessionForm
* /Signup
  * SessionForm
* /spots
* /spots/:spotId
  * SpotShow (profile)
* /spots/:spotId/edit
  * SpotForm



