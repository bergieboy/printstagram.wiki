# React Component Hierarchy with Wireframes

* `Root` 
  * App
    * NavBar
    * MainPage
    * Footer

## `NavBar` 
  * Components:
    * `SessionButtonContainer` + `SessionButton`
       * State: `Session`

## `Photos`
  * `PhotoIndexContainer` + `PhotoIndex` (Users Feed)
    * Photos, Comments, and Likes
    * Route: `/#/feed`
    * State: `photos`, `users`
      * Components:
        * `PhotoIndexItem`
        * State: `photos[:id]`, `users[:id]`, `user_followers[:id]`, `comments[:id]`, `likes[:id]`

![User's Feed](https://github.com/bergieboy/printstagram/blob/master/instagram/app/assets/images/wireframes/feed.png)

  * `ProfileIndexContainer` + `PhotoIndex` (Profile Page)
    * Route: `/#/users/:userId`
    * State: `photos`, `users`
      * Components:
        * `PhotoIndexItem`
        * State: `photos[:id]`, `users[:id]`, `user_followers[:id]`

![Users's Profile](https://github.com/bergieboy/printstagram/blob/master/instagram/app/assets/images/wireframes/profile.png)

  * `PhotoFormContainer` (Modal on Profile Page ONLY)
    * State: `photos[:id]`, `users[:id]`, `comments[:id]` (for editing caption ONLY if current_user is author of first comment)
    * Add Photo Form
      * Route: `/#/photos/new`
    * Edit Photo Form
      * Route: `/#/photos/edit`

![Add Photo Modal](https://github.com/bergieboy/printstagram/blob/master/instagram/app/assets/images/wireframes/add_photo_modal.png)

![Edit Photo Modal](https://github.com/bergieboy/printstagram/blob/master/instagram/app/assets/images/wireframes/edit_post.jpg)

  * `PhotoShowContainer` + `PhotoShow` (Modal on Profile Page ONLY)
    * Photos, Comments, and Likes
    * Route: `/#/photos/:photoId`
    * State: `photos[:id]`, `users[:id]`, `comments[:id]`, `likes[:id]`

![Photo Show](https://github.com/bergieboy/printstagram/blob/master/instagram/app/assets/images/wireframes/photo_show_modal.png)

## `Session`
  * Login Modal
  * `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` and `/#/signup`
    * State: `errors.login`

![Session View](https://github.com/bergieboy/printstagram/blob/master/instagram/app/assets/images/wireframes/session.png)
