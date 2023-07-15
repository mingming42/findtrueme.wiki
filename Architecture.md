# Architecture
<img width="674" alt="pic1" src="https://github.com/serinryu/findtrueme/assets/74564995/dfe7354a-5357-42fb-9f5c-740f17202570">

The monolithic server focuses on rendering views, handling user interfaces, and serving static assets
, while the API server handles data retrieval and manipulation tasks.


## 1. findtrueme Monolithic Server 
- Tech Stack : Nodejs, Express, MySQL, pug

In this case, it is a monolithic web application built with Node.js and pug (a template engine). When a client sends a request, the web application on the server communicates with the database server to retrieve all the necessary data. The server then renders the entire page and sends it back to the client. This architecture follows a single-server setup and can be classified as a monolithic architecture.

Later, I will build a web application divided into separate backend and frontend components, built with Node.js for the backend and React.js for the frontend. When rendering is required, the frontend directly sends API requests to the backend server to retrieve the data needed for that specific portion. This allows for partial re-rendering of the page instead of rendering the entire page again. This architecture separates the backend and frontend servers, following a microservices architecture or a more modular and distributed architecture.


### 1.1 API document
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

> Why should users register domains that they will use, before using API?
> * 👉 Because domain registration provides an additional layer of security and control over API usage!
> * The registration of domains is typically enforced as a security measure to control access to the API and protect the resources it exposes. By requiring developers to register their domains, the API provider can maintain control over who can access and utilize the API. Registering a domain helps in several ways:
> * Security: It allows the API provider to verify the identity and intentions of the developers who are accessing the API. This helps prevent unauthorized access and misuse of the API.
> * Usage tracking and analytics: Registering domains provides visibility into the usage patterns and behavior of developers accessing the API. This information can be valuable for monitoring and managing API usage.
> * Rate limiting and throttling: With registered domains, the API provider can implement rate limiting or throttling mechanisms to control the number of requests made by each domain. This helps prevent abuse, manage server resources, and ensure fair usage of the API.

![Screenshot 2023-07-15 at 3 23 56 PM](https://github.com/serinryu/findtrueme/assets/74564995/f91301a0-2c72-4271-959b-3b8787d19450)

- In the current project, the service users and API users (developers) are not separated, meaning that when a service user registers a domain, they can also use the API. However, in a more typical structure, it is more appropriate to separate the User table and ApiUser table for management purposes.
  - In this context, the User table is used to store information about service users. It includes personal information, authentication details (e.g., login information), and permission settings. Service users generally have access to the service's features and functionalities.
  - On the other hand, the ApiUser table is used to store information about API users (developers). It contains details that developers register and manage to use the API. This can include identifiers, API keys or access tokens, access control, and authentication settings. API users primarily utilize the service's API to request data and integrate the service's functionalities into their applications or systems.
  - By separating service users and API users and managing them separately, it becomes possible to distinguish their roles and permissions, as well as handle security and authentication-related issues more effectively.
