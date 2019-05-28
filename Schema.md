# Users

|column name   |type   |notes  |
|---|---|---|
|id   |integer  |not null, primary key   |
|username   |string  |not null, unique, indexed   |
|email   |string   |not null, unique, indexed   |
|profile_img   |string   |can be null or unique: if none is uploaded, user gets a default profile pic   |
|password_digest   |string   |not null, unique   |
|session_token   |string   |not null, unique, indexed  |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |
|verified   |boolean   |not null (stretch goal: give verified users a check mark)   |

* index on username, email, session_token, unique: true

# Videos
|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|title   |string   |not null   |
|description   |text   |not null   |
|thumbnail_img   |text   |can be null: default thumbnail is taken from frame in the video   |
|author_id   |integer   |not null, foreign key, indexed   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* author_id references a user 

# Comments

|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|video_id   |integer   |not null, foreign key, indexed  |
|author_id   |integer   |not null, foreign key, indexed   |
|parent_comment_id   |integer   |foreign key, indexed   |
|body   |text   |not null   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* author_id references a user 

# likes 
polymorphic association; allows one table for likes on both videos and comments
 
belongs to :likeable

|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|like_value   |integer   |not null (1 for a like, -1 for a dislike)   |
|type   |string   |not null ("video" or "comment")   |
|liked_object_id   |integer   |not null, foreign key, indexed  |
|user_id   |integer   |not null, foreign key, indexed   |

index on [:liked_object_id, :user_id], unique: true

# Subscriptions (join table)

|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|user_id   |integer   |not null, foreign key, indexed   |
|channel_id   |integer   |not null, foreign key, indexed   |

both user_id and channel_id point to a user: the former is the subscriber, the latter is the content creator they're subscribing to

index on [:channel_id, :user_id], unique: true
