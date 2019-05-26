**1. Upload to Heroku**

**2. New account creation/login**
* Should be a standard auth setup
* Don't need to have account/be logged in to watch vids
* But do need to be logged in to upload vids or like/comment/subscribe

**3. Video upload and playback**
* Upload videos that persist to the site
* Can only upload when signed in
* Can view videos regardless of whether signed in
* Should be able to implement one of the bonus features, a view count, without much trouble
* Specific playback features to implement:
* * Can switch video from windowed to fullscreen and back
* * Can adjust volume
* * Certain button presses affect playback (press spacebar to play/pause, M to mute, left/right arrow keys go forward/back 5 seconds, double click to go fullscreen)

**4. Likes/dislikes for videos**
* Buttons beneath video
* Displays dynamic bar of likes/dislikes ratio and totals
* Need to be signed in to like/dislike
* Can be disabled by uploader

**5. Comments**
* Can reply to a parent comment
* Need to be signed in to comment
* Can be disabled by uploader
* Can be moderated/deleted by uploader? 

**6. Search**
* Displays videos with relevant keywords
* Search bar has near-instantaneous autocomplete
* Can sort search results by various categories (upload date, number of views, length, video quality, "relevance")

**7. Production README**

**Bonus: Additional video playback features**
* Change video quality/resolution/frame rate & control playback speed
* Videos can have annotations/closed captions
* Playback does not begin if video link opened in a background tab (will have to check if this is a browser feature)

**Bonus: Number of plays**
* Updates with each play and displays beneath video
* Will have to determine the simplest way to implement this. Probably easier to augment the count upon rendering the page than upon completion of video, for instance 
* Can be called in searches elsewhere on site

**Bonus: Upvotes/downvotes for comments**
* Only upvote tallies are made visible; clicking downvote presumably adds to a total somewhere in the backend that determines whether to show the comment
* Can sort by newest comments or YouTube's "top comments" which has some unknown algorithm for combining number of upvotes and recency 
* * Will definitely be easier to implement a cruder version of this, perhaps sorting just by number of upvotes

**Bonus: Channels and subscriptions**
* Users can both upload their own videos and subscribe to other users (no separate Channel model)
* Build out channel pages to show latest and top videos, offer "about" info, give fans a place to subscribe
* Latest content from a user's subscriptions should appear upon loading the site when logged in; recommendation algorithms are well beyond the scope of this project, so in practice the splash page probably won't look too different from the subscriptions tab
* Subscriptions tab that shows latest uploads from subscriptions in chronological order