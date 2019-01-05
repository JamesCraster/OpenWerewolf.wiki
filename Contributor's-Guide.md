# Building OpenWerewolf from source
Clone the repository:
```
   git clone https://www.github.com/JamesCraster/OpenWerewolf
   cd OpenWerewolf
```
Now [install Node.js](https://nodejs.org/en/download/) for your platform (the LTS version is recommended.)  
Then [install Redis](https://redis.io/download) for your platform (the 'stable' version is recommended)  
Now install development prerequisites using npm:
```
   sudo npm install -g typescript
   sudo npm install -g sass
   sudo npm install -g typedoc
   sudo npm install -g babel-cli babel-preset-react
```
Then run within the OpenWerewolf directory to install dependencies:
```
  npm install
```
Now build and run OpenWerewolf:
```
  npm run build
  npm start
```
Now navigate to [localhost:8081](https://localhost:8081) and OpenWerewolf is running!
## Backend

The backend of OpenWerewolf is written entirely in [Typescript](https://www.typescriptlang.org/), using
Node.js, express to serve static assets, and socket.io to send data between the client and server. The markup is written in Pug. I use express-session and connect-redis to store sessions. The database is MySQL. Bcrypt is used to encrypt passwords.

## Frontend

The frontend of OpenWerewolf uses Semantic UI, Sass, JQuery, React and socket.io. 

## Documentation

The documentation is written using Typedoc. Run `npm run builddocs` to generate documentation.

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