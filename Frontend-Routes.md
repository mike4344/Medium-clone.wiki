
# **User-facing routes**
# `/login`
**Log in page**
This page displays log in form
> * `GET /login`
> * `POST /login`
# `/signup`
This page displays a signup form
**Sign up page**
> * `GET /signup`
> * `POST /signup`
# `/`
* To an unauthorized user this page displays the top ten trending stories and their associated likes as well as the navigation bar with login/signup, search bar and logo linking to homepage. 
* To an authorized user this page displays displays the top ten trending stories as well as a curated feed of stories as well as the navigation bar with logout, User features drop down menu, search bar and logo linking to homepage. 
> * `GET /`
# `/stories/create`
This page displays the story creation form which an authorized user can create there own story as well as the navigation bar
> * `GET /stories/create`
> * `POST /stories/create`
# `/stories/:id`
This page displays a specific story along with all relevant content, comments, likes, suggested stories, author information, follow button and navigation bar
> * `GET /stories/:storyId`
> * `PUT /stories/:storyId`
> * `DELETE /stories/:storyId`
# `/users/:userId`
This page displays current profile information and an edit/delete profile button as well as a navigation bar
> * `GET /users/:userId`
> * `DELETE /users/:userId`
# `/users/:userId/edit`
This page will display a form with all current profile information in editable fields for user to update as well as a navigation bar
> * `GET /users/:userId/edit`
> * `PUT /users/:userId/edit`

