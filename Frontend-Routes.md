Our components are organized as follows:

* Root
* * App
* * * NavBar
* * * (main component goes here)
* * * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
* * VideoSidebarIndex // should appear on every page as part of sidebar
* * * VideoSidebarIndexItem
* * VideoIndex       // should only appear on splash page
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
* * VideoShow
* * CommentForm // both write and edit a comment
* * CommentIndex
* * * CommentIndexItem