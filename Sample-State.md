```

{
  entities: {
          //not really sure why the top line isn't rendering in MD?
	users: {
        1: {
            id: 1,
            username: "BrrapLiveCake",
            email: "business@brc.com",
            profile_img: "brc_photoshop.jpg",
            verified: true,
            authored_video_ids: [1, 3],
            authored_comment_ids: [2],
            subscribed_channel_ids: [2],  
            liked_video_ids: [2],
            disliked_video_ids: [],
            liked_comment_ids: [],
            disliked_comment_ids: [1],
        }, 
        2: {
            id: 2, 
            username: "Talking Video Games",
            email: "janedoe@gmail.com",
            profile_img: "video_games.jpg",
            verified: false,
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
            email: "sonic123456@yahoo.com",
            profile_img: null,      //this user hasn't uploaded a profile pic, and so has a default one instead
            verified: false,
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
            title: "We Play A Video Game And Don't Yell!",
            description: "Me and my friends get together for a productive gaming session while using our inside voices!",
            thumbnail_img: "positive_gaming.jpg",
            author_id: 1,
            num_likes: 1, 
            num_dislikes: 1 

        },
        2: {
            id: 2,
            title: "YouTube vs. VousTube",
            description: "An analysis of why VousTube is better",
            thumbnail_img: "tube_comparator.jpg",
            author_id: 2,
            num_likes: 1, 
            num_dislikes: 0, 
        },
        3: {
            id: 3,
            title: "SCARIEST GAME EVER!!!",
            description: "_Horizon: Zero Dawn_ has some terrifying creature designs, but they unnerve me more than they make me want to scream",
            thumbnail_img: "horizon_photoshop.jpg",
            author_id: 1,
            num_likes: 0, 
            num_dislikes: 0
 
        }
    },
    comments: {
        1: {
            id: 1,
            video_id: 1,
            author_id: 3,
            parent_comment_id: null,   //not every comment has a parent comment
            body: "I prefer more yelling in my gaming content 0/10"
            num_likes: 0, 
            num_dislikes: 1, 
        },
        2: {
            id: 2,
            video_id: 1,
            author_id: 1,
            parent_comment_id: 1, 
            num_likes: 1, 
            num_dislikes: 0, 
            body: "well then this isn't the channel for you buddy"
        }
    },
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    videoForm: ["You must upload a video"], ["Video needs a title"], ["Video needs a description"],
    commentForm: ["Comment can't be blank"]
  },
  session: { currentUserId: 1 }
}

```		
