# React Component Hierarchy with Wireframes

* Root 
  * App
    * NavBar
    * MainPage
    * Footer

## NavBar 
  * (Login Modal)
  * Components:
    * SessionButtonContainer + SessionButton
       * State: Session

## Photos
  * PhotoIndexContainer + PhotoIndex (Users Feed)
    * Route: /#/feed
    * State: photos, users
      * Components:
        * PhotoIndexItem
        * State: photos[:id], users[:id]

  * ProfileIndexContainer + PhotoIndex (Profile Page)
    * Route: /#/users/:userId
    * State: photos, users
      * Components:
        * PhotoIndexItem
        * State: photos[:id], users[:id]

  * ChirpShowContainer + ChirpShow (Modal on Feed or Profile Page)
    * Route: /#/photos/:photoId
    * State: photos[:id], users[:id]

## 