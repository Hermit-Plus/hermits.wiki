# Getting Started
The structure of the app is constantly changeing. With that said, somethings are constant.

The client folder holds the code for the frontend.

The server folder holds the code for the backend.

Currently, the best and quickest way to get up and running for review of the site is to;

## Quick Start
after you unpack the zip file, cd into the client folder and run:
1) npm install - this will install everything you need to have. Review the Package.json file to see what is being installed.
2) npm run server - script in package.json that spins up the JSON server.
3) npm run start - script in package.json that spins up the local frontend server for react.

The JSON server will use localhost: 8001 and the frontend will run on localhost: 3000.

The JSON server is pulling data from hermits.json located in the data folder in src.

Server code is still in process. Currently you can register, login and logout, but is buggy. Auth currently does not restrict the frontend routing. Server is written in express and uses MongoDB as the database. Notice the folder structure. if you are wanting to use the backend functionality, you need to be in the **root** folder, *not server or client*, and run npm install.