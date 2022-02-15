## Auth/Users

Users can login, use a demo account, or signup and create a new account.

- `GET /login`
- `POST /login`
- `GET /signup`
- `POST /signup`

## Videos

Users can view videos posted by other users and post a new video.

- `GET /videos`
- `GET /videos/<video_id>`
- `POST /videos/upload`
- `PUT /videos/<video_id>`
- `DELETE /videos/<video_id>`

## Comments 

Logged in users can leave comments on videos and comments.

- `GET /videos/<video_id>/video-comments`
- `POST /videos/<video_id>/video-comments`
- `PUT /videos/<video_id>/video-comments/<comment_id>`
- `DELETE /videos/<video_id>/video-comments/<comment_id>`

## Likes 

Logged in users can like videos and comments.

- `GET /videos/<video_id>/likes`
- `GET /videos/<video_id>/video-comments/<comment_id>`
- `POST /videos/<video_id>/likes`
- `POST /videos/<video_id>/video-comments/likes`
- `DELETE /videos/<video_id>/likes`
- `DELETE /videos/<video_id>/video-comments/<comment_id>/likes`

## SUBSCRIBERS 

Logged in users can subscribe to others to keep up with any new videos they upload.

- `GET /users/channels/<user_id>`
- `POST /users/channels/<user_id>`
- `DELETE /users/channels/<user_id>`