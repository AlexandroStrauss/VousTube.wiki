**New account creation/login**
* Pretty boilerplate
* Don't need to have account/be logged in to watch vids
* But do need it to upload vids or like/comment/subscribe

**Production README**

**Upload to Heroku**

**Video upload and playback**
* Upload videos that persist to the site
* Can only upload when signed in
* Some sort of ContentID system that blocks videos using certain footage? (almost certainly well beyond what I can do, much less in 10 days)
* Can view videos regardless of whether signed in
* Specific playback features to (possibly) implement
* * Video size can change (normal, theater mode, fullscreen)
* * Change video quality/resolution/frame rate & control playback speed
* * Change volume
* * Videos can have annotations/closed captions
* * Certain button presses can have playback effects (press spacebar to play, double click to go fullscreen)
* * Playback does not begin if video link opened in a background tab (might be a browser feature)

**Likes/dislikes for videos**
* Buttons beneath video
* Displays dynamic bar of likes/dislikes ratio and totals
* Need to be signed in to like/dislike
* Can be disabled by uploader

**Comments**
* Can reply to a parent comment
* Need to be signed in to comment
* Can be disabled by uploader
* Can be moderated/deleted by uploader? 

**Search**
* Displays videos with relevant keywords
* Search bar has near-instantaneous autocomplete
* Can sort search results by various categories (upload date, number of views, length, video quality, "relevance")

**Bonus: Number of plays**
* Updates with each play and displays beneath video
* Perhaps easiest if tallied when hitting play button or rendering page? 
* Can be called in searches elsewhere on site

**Bonus: Upvotes/downvotes for comments**
* Only upvote tallies are made visible; clicking downvote presumably adds to a total somewhere in the backend that determines whether to show the comment
* Can sort by newest comments or YouTube's weird "top comments" thing which seems to combine number of upvotes and recency (might simply sort by number of upvotes)

**Bonus: Channels and subscriptions**
* This, uh, seems like it should be a main feature?
* Is there any genuine difference between a channel and the user who makes that channel? 
* Users can both upload their own videos and subscribe to other users
* Latest content from subscriptions should appear upon loading the site when logged in
* Subscriptions tab that shows latest uploads from subscriptions in chronological order