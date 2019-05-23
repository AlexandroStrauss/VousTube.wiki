Our components are organized as follows:

* Root
* * App
* * * NavBar
* * * (main component goes here)
* * * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
* * VideoIndex
* * * VideoIndexItem

* /login
* * SessionForm

* /signup
* * SessionForm

* /subscriptions
* * VideoIndex

* * * VideoIndexItem
* /users/:userId

* * ProfileComponent
* * VideoIndex
* * * VideoIndexItem

* /videos/new 
* * VideoForm

* /videos/videoId
* * CommentIndex
* * * CommentIndexItem

* /videos/:videoId/comments/new
* * CommentForm

* /videos/:videoId/comments/:commentId/edit
* * CommentForm