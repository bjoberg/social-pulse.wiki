# Steps to deploy application to Heroku
- Push changes upstream: BRANCH->development->testing->master
- Checkout master branch: `git checkout master` and `git pull`
- Make sure you are logged into [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
- Add Heroku remote `heroku git:remote -a social-pulse`
- Run `chmod +x deploy.sh`
- Run `./deploy.sh`
  - If an error occurs while running deploy.sh, make sure to correct errors and manually finish the script
    - e.g. If you forgot to add the Heroku remote, the push to Heroku will fail and you will need to run the last three lines of deploy.sh yourself after adding the remote