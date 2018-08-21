## Install Dev Prerequisites
Install Node.js, then clone the repository and run:
```
   npm install -g typescript
   npm install -g sass
   npm install -g typedoc
   npm install --save-dev babel-cli babel-preset-react
```
Then run:
```
  npm install
```
## Backend

The backend of OpenWerewolf is written entirely in [Typescript](https://www.typescriptlang.org/), using
Node.js, express to serve static assets, and socket.io to send data between the client and server. The markup is written in Pug. I use express-session and connect-redis to store sessions. The database is MySQL. Bcrypt is used to encrypt passwords.

## Frontend

The frontend of OpenWerewolf uses Semantic UI, Sass, JQuery, React and socket.io. 

## Documentation

The documentation is written using Typedoc. Run ./build -d to generate documentation.

## Build for release/deployment

Run ./build -r to create a release folder (Ensure you have deleted any existing release folder beforehand).
You can then run ```node release/app.js```
## Run during development
On mac or linux you can use:
```
   ./watch
```
To watch for changes, and then run ```node app.js``` when needed.

Otherwise:
```
   sass Client/main.scss Client/main.css
   tsc
   node app.js
```