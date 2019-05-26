# HTML

* GET / StaticPagesController #root

# API endpoints

## users

* GET /api/users/:id – returns channel information: primarily uploaded videos, but also potentially the option to subscribe
* POST /api/users – sign up

## session
* POST /api/session
* DELETE /api/session

## videos

* GET /api/videos – returns relevant videos, filtered by data/params
* GET /api/videos/:id – return a specific video
* POST /api/videos – upload a video
* PATCH /api/videos/:id – edit a video (really just its title and description)
* DELETE /api/videos/:id – delete a video

## comments

* POST /api/videos/:video_id/comments – post a comment
* PATCH /api/videos/:video_id/comments/:id – edit a comment
* DELETE /api/videos/:video_id/comments/:id – delete a comment

## likes (polymorphic)

* POST /api/videos/:video_id/likes – like/dislike a video
* POST /api/comments/:comment_id/likes – like/dislike a comment
* DELETE /api/videos/:video_id/likes – delete a like/dislike
* DELETE /api/comments/:comment_id/likes – delete a like/dislike

## subscriptions

* POST /api/users/:user_id/subscriptions – subscribe to a user
* DELETE /api/users/:user_id/subscriptions – unsubscribe
