

{
  entities: {


          //not really sure why the top line isn't rendering in MD?
	users: {
        1: {
            id: 1,
            username: "BrrapLiveCake",
            authored_video_ids: [1, 3],
            authored_comment_ids: [2],
            subscribed_channel_ids: [2],  //perhaps these next four lines are overkill?
            liked_video_ids: [2],
            disliked_video_ids: [],
            liked_comment_ids: [],
            disliked_comment_ids: [1],
        }, 
        2: {
            id: 2, 
            username: "Literally Just ContraPoints",
            authored_video_ids: [2],
            authored_comment_ids: [],
            subscribed_channel_ids: [1],

            liked_video_ids: [1],
            disliked_video_ids: [],
            liked_comment_ids: [2],
            disliked_comment_ids: [],

        },
        3: {
            id: 3,
            username: "xXx_g4m3r_xXx", 
            authored_video_ids: [], //not every user makes videos and that's ok
            authored_comment_ids: [1],
            subscribed_channel_ids: [1],

            liked_video_ids: [],
            disliked_video_ids: [1],
            liked_comment_ids: [],
            disliked_comment_ids: [],

        }
    },
    videos: {
        1: {
            id: 1,
            title: "PROSOCIAL, INTERSECTIONAL GAMING WITH NO SLURS OF ANY KIND!",
            description: "Me and my diverse group of friends from a variety of racial and socioeconomic backgrounds get together for a productive gaming session!",
            author_id: 1
        },
        2: {
            id: 2,
            title: "YouTube vs. VousTube",
            description: "Of course ContraPoints is here! You can't possibly call yourself the best video site if you don't have ContraPoints!",
            author_id: 2
        },
        3: {
            id: 3,
            title: "SCARIEST GAME EVER!!!",
            description: "_Horizon: Zero Dawn_ is an unflinching look at the ever-increasing dangers of capitalistic technocracy.",
            author_id: 1 
        }
    },
    likes: {
        1: {
            id: 1,
            is_like: false, //allows likes and dislikes to be objects of the same type. this is a dislike
            video_id: 1,
            user_id: 3
        },
        2: {
            id: 3,
            is_like: true,
            video_id: 1,
            user_id: 2
        },
        3: {
            id: 3, 
            is_like: true,
            video_id: 2,
            user_id: 2
        }
    },
    comments: {
        1: {
            id: 1,
            video_id: 1,
            author_id: 3,
            parent_comment_id: null,   //not every comment has a parent comment
            body: "I prefer more ethnonationalist dogwhistling with my gaming content 0/10"
        },
        2: {
            id: 2,
            video_id: 1,
            author_id: 1,
            parent_comment_id: 1, 
            body: "well then this isn't the channel for you buddy"
        }
    },
    comment_likes: {
        1: {
            id: 1,
            comment_id: 1,
            user_id: 1,
            is_like: false     //same as video likes/dislikes
        },
        2: {
            id: 2, 
            comment_id: 2,
            user_id: 2,
            is_like: true
        }
    }
    subscriptions: { 
        1: {
            id: 1,
            user_id: 1,   //both user_id and channel_id are User instances. the user here subscribes to a channel
            channel_id: 2
        },
        2: {
            id: 2,
            user_id: 2,
            channel_id: 1
        }
    }
  }
}

		
