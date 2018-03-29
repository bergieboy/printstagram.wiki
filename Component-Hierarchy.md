# React Component Hierarchy with Wireframes

* Root 
  * App
    * NavBar
    * MainPage
    * Footer

## NavBar 
  * Components:
    * SessionButtonContainer + SessionButton
       * State: Session

## Photos
  * PhotoIndexContainer + PhotoIndex (Users Feed)
    * Photos, Comments, and Likes
    * Route: /#/feed
    * State: photos, users
      * Components:
        * PhotoIndexItem
        * State: photos[:id], users[:id], comments[:id], likes[:id]

  * ProfileIndexContainer + PhotoIndex (Profile Page)
    * Route: /#/users/:userId
    * State: photos, users
      * Components:
        * PhotoIndexItem
        * State: photos[:id], users[:id]

  * PhotoShowContainer + PhotoShow (Modal on Feed or Profile Page)
    * Photos, Comments, and Likes
    * Route: /#/photos/:photoId
    * State: photos[:id], users[:id], comments[:id], likes[:id]

## Session
  * Login Modal
  * SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login

## SearchUsers
  * UserSearchIndexContainer + UserSearchIndex
  * Route: /#/
  * State: ui
  * Components:
    * UserSearchIndexItem
    * State: none (will be made with separate ajax)