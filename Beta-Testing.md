# Overview
* **Product**: [http://social-pulse.herokuapp.com/](http://social-pulse.herokuapp.com/)
* **Code**: [testing iteration](#)
* **Bug Reporting**: [bug tracker](https://github.com/bjoberg/social-pulse/issues)

**Recommended**: It is recommended that you test our product using [this link](http://social-pulse.herokuapp.com/). Using this link will allow you full functionality without having to download anything locally.

**Not recommended**: If you would like to test our code locally, please follow the steps below. Again, this is **not recommended** because you will have to download all dependencies and posting to Facebook will not work because the app is in development mode.

# Local Setup [not recommended]
## Prerequisites
Please make sure the following items are installed on your local machine.
* [MongoDb](https://docs.mongodb.com/manual/installation/#tutorials)
* [Nodejs](https://nodejs.org/en/download/)
* [NPM](https://nodejs.org/en/download/)

## Installation
1. Clone or fork this repository by running the following on the command: `git clone https://github.com/bjoberg/social-pulse`
2. Within the terminal, navigate to your local repository (/social-pulse) and install all external packages by running the command: `npm install`
3. In a new terminal tab start your local mongo daemon by running: `mongod`
4. Finally, in another new terminal tab, run the following (in /social-pulse directory) to start the local server: `npm start`

## Post Installation
1. In a new terminal tab navigation into `/social-pulse/server` and run the command `node userSandbox.js` to fill your local mongoDB instance with users.
2. Using Postman query the users with the following route: `localhost:8000/api/v1/users`. More details on the API can be found [here](https://github.com/bjoberg/social-pulse/wiki/API-Documentation-Overview).