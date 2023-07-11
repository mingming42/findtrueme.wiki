# Architecture
<img width="674" alt="pic1" src="https://github.com/serinryu/findtrueme/assets/74564995/f6799016-47da-4755-ad37-5c1fa365b569">


## 1. findtrueme Single Server 
- Tech : Nodejs, Express, MySQL, pug

### API document
> Since the backend and frontend servers are not separated, all the functionality of the application needs to be handled by a single server.

```
[global routers]
/ -> Home
/join -> Join
/login -> Login 

[user routers]
GET /users/{:id}
PATCH /users/{:id} -> delete user
GET /users/{:id}/edit -> edit user form
PUT /users/{:id}/edit -> edit user
POST /users/{:id}/follow  -> follow or unfollow user

[posts routers]
GET /posts 
GET /posts/search -> search
GET /posts/upload -> upload post form
POST /posts/upload -> upload post
GET /posts/{:id} -> detail 
PATCH /posts/{:id} -> delete post
GET /posts/{:id}/edit -> edit post form
PUT /posts/{id}/edit -> edit post
POST /posts/{:id}/like -> like or unlike post
GET /posts/hashtag/{:hashtag} -> Hashtag posts

[comments routers]
POST /comments
PUT /comments/{:id} -> edit comment
PATCH /comments/{:id} -> delete comment
POST /comments/{:id}/like -> like comment
```

## 2. API Client / Server

<img width="674" alt="pic2" src="https://github-production-user-asset-6210df.s3.amazonaws.com/74564995/252541594-1f85f170-c36a-4751-8d31-4d754c4b980d.png">
