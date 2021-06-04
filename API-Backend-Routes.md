# API Routes Documentation
- This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

### Session
- `POST /api/auth/signup` Signs a new user up 
- `POST /api/auth/login` Logs in a user 
- `DELETE /api/auth/` Logs out a user 

### Home
- `GET /api/tweets` Returns all tweets

### Profile
- `GET /api/user/:id` Returns the profile information for one user
- `PUT /api/user/:id` Edits a user's profile information

### User's Tweets, Replies, and Likes
- `GET /api/user/:id/tweets` Returns the profile information for one user's tweets
- `GET /api/user/:id/replies` Returns the profile information for one user's replies
- `GET /api/user/:id/media` Returns the profile information for one user's media
- `GET /api/user/:id/likes` Returns the profile information for one user's likes

### Tweets
- `GET /api/tweets/:id` Returns one tweet
- `POST /api/tweets` Creates a tweet
- `DELETE /api/tweets/:id` Deletes a tweet

### Replies
- `GET /api/replies/:id` Returns all tweet's replies
- `POST /api/replies/:id` Creates a reply
- `DELETE /api/replies/:id` Deletes a reply

### Followers
- `GET /api/follows/:id` Returns all followers
- `POST /api/follows` Creates a new follower
- `DELETE /api/follows/:id` Deletes a follower

### Images
- `POST /api/images` Creates a new image attachment