# Shipserv Coding Challenge
React app to display data to the user about bookings, itineraries, and other important info.

## installation
This project is using node version 8. **If node version 8 is running on your machine please skip the next step**.

* install nvm
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash

Or

wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash

Then
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"


* At the root folder run
./install.sh

Or at the terminal run

nvm install 8 &&
nvm use 8 &&
npm i &&
npm run build &&
npm run start-dev 

npm run build will run webpack and create bundle.js at dist/ directory
runs webpack-dev-server and serve to localhost:8080
