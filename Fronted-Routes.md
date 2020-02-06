#Frontend Routes

##component file tree

|- frontend
   |-components
      |- Root.jsx
      |- App.jsx
      |- users
      |- nav
      |- main
         |- search 
         |- photowall 
      |- spot
         |- spot profile
         |- calendar
         |- reviews
      |- user
         |- form 

## component structure

* Root 
  * App
    * NavBar
       * dropdown
    * (main components)
    * Footer

#component routes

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



