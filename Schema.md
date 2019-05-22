# Users

|column name   |type   |notes  |
|---|---|---|
|id   |integer  |not null, primary key   |
|username   |string  |not null, unique, indexed   |
|email   |string   |not null, unique, indexed   |
|password_digest   |string   |not null, unique   |
|session_token   |string   |not null, unique, indexed  |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |
|verified   |boolean   |not null (stretch goal: give verified users a check mark or something)   |

* index on username, email, session_token, unique: true

# Videos
|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|title   |string   |not null   |
|description   |text   |not null   |
|author_id   |integer   |not null, foreign key, indexed   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* author_id references a user 

# Likes
|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|is_like   |boolean   |not null (lets us store likes and dislikes in same table)   |
|video_id   |integer   |not null, foreign key, indexed  |
|user_id   |integer   |not null, foreign key, indexed   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

index on [:video_id, :user_id], unique: true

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

# Comment_likes
|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|is_like   |boolean   |not null (lets us store likes and dislikes in same table)   |
|comment_id   |integer   |not null, foreign key, indexed  |
|user_id   |integer   |not null, foreign key, indexed   |

index on [:comment_id, :user_id], unique: true

# Subscriptions (join table)

|column name   |type   |notes  |
|---|---|---|
|id   |integer   |not null, primary key   |
|user_id   |integer   |not null, foreign key, indexed   |
|channel_id   |integer   |not null, foreign key, indexed   |

both user_id and channel_id point to a user: the former is the subscriber, the latter is the content creator they're subscribing to

index on [:channel_id, :user_id], unique: true
