Setting up Liantichess on Heroku's UI is one of the simplest ways to setup a Liantichess dev instance. Follow the instructions given below.

## Prerequisites
- [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#install-the-heroku-cli) for setting buildpacks.
- [Mongo daemon](https://docs.mongodb.com/manual/installation/)

## Project setup
Create a Heroku app (both app name and region do not really matter). Then go to the `Deploys` tab in Heroku UI and select `Connect to GitHub` and click to search and select your fork of Liantichess. Once that is done click on `deploy` (you could also select automatic deploy if you want heroku to automatically publish changes to your Dev instance). Then issue the following commands in Heroku CLI to set the necessary buildpacks.
```
heroku buildpacks:set heroku/python --app appname
heroku buildpacks:add --index 1 heroku/nodejs --app appname
```
In Heroku UI set config var `URI` to the app URL without trailing slash (example, `http://appname.herokuapp.com`) and set `MONGO_HOST` to a MongoDb connect URI that has credentials included. Other config vars that can be set are mentioned [here](https://github.com/SriMethan/Liantichess/wiki/Dev-Settings#heroku-config-vars).

## Start server
To start your heroku instance go to the `Resources` tab and enable the web dyno. Then click on `Open App` close to the top right corner.