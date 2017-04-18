# Testing Overview
* **Product**: [http://social-pulse.herokuapp.com/](http://social-pulse.herokuapp.com/)
* **Code**: [beta testing](https://github.com/bjoberg/social-pulse/releases/tag/v0.3.0)
* **Bug Reporting**: [bug tracker](https://github.com/bjoberg/social-pulse/issues)

**Recommended**: It is recommended that you test our product using [this link](http://social-pulse.herokuapp.com/). Using this link will allow you full functionality without having to download anything locally.

**Not recommended**: If you would like to test our project locally, please follow the steps below. Again, this is **not recommended** because you will have to download all dependencies and posting to Facebook will not work because the app is in development mode.

# Facebook Testing Account
Facebook has not approved our application for public use yet so for now you need to sign into our test user Facebook account.

**Note**: Before you can use our application you must log yourself out of Facebook. Facebook stores your personal credentials in your browser, and the application will not work if you are not logged into the test user account.

**Test User Credentials**:
* **email**: jsp506@outlook.com
* **password**: SocialPulse1234

# Local Setup [not recommended]
## Prerequisites
Please make sure the following items are installed on your local machine.
* [MongoDb](https://docs.mongodb.com/manual/installation/#tutorials)
* [Nodejs](https://nodejs.org/en/download/)
* [NPM](https://nodejs.org/en/download/)

## Installation
1. Download the [beta testing](https://github.com/bjoberg/social-pulse/releases/tag/v0.3.0) release to your local computer
2. Within the terminal, navigate to your downloaded version and install all external packages by running the command: `npm install`
3. In a new terminal tab start your local mongo daemon by running: `mongod`
4. Finally, in another new terminal tab, run the following (in /social-pulse directory) to start the local server: `npm start`
5. Once the server starts open your browser and navigate to [http://localhost:8000/](http://localhost:8000/)