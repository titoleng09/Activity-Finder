Bored? — Activity Finder

An Express app that suggests random activities using the Bored API. Filter by activity type and number of participants.

Features

GET / — loads a random activity on page visit
POST / — filters by type and number of participants
Returns a random result from matching activities
Graceful error handling when no activities match
Getting started

# 1. Clone and install

git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git

cd YOUR_REPO && npm install


# 2. Run (no .env needed — no auth required)

node index.js


# 3. Open browser

http://localhost:3000

Powered by bored-api.appbrewery.com — no API key required.

Routes

Method	Route	Description
GET	/	Fetch a random activity
POST	/	Filter by type + participants
Tech stack

Node.js + Express
Axios
EJS
body-parser
