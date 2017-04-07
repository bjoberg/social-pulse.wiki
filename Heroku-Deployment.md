# Steps to deploy application to Heroku
- Push changes upstream: ->development->testing->master
- Checkout master branch: `git checkout master`, `git pull`
- Make sure you have [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) downloaded and you are logged
- Add Heroku remote `heroku git:remote -a social-pulse` if it is not already
- Run `chmod +x deploy.sh`
- Run `./deploy.sh`