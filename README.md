# TerraVision
Media hosting and viewing 

Stack

db-mongo: The official MongoDB image. This stores your user accounts and movie metadata.
db-redis: The official Redis image. This handles session tokens and "resume" timestamps.
api-auth: A Node.js container dedicated to login, registration, and issuing JWT tokens.
api-server: Your main Webserver. It talks to the DBs and serves the frontend.
worker-transcoder: This is your specialized FFmpeg tool.
frontend: A simple Nginx container or a Node container to serve your HTML/HLS.js files.
