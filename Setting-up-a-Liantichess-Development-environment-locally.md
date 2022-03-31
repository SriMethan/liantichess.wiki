If you would like to setup Liantichess locally then follow the steps given below or simply check out the [README.md file](https://github.com/SriMethan/Liantichess#installation)

## Prerequisites
- [Mongo daemon](https://docs.mongodb.com/manual/installation/)
- [Python 3 and pip3 from python](https://docs.python.org/3/installing/index.html)
- [yarn](https://classic.yarnpkg.com/lang/en/docs/install/#windows-stable) - yarn Requires [Node.js (10.17.0 or later) and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- You might have to install [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#install-the-heroku-cli) if you want to locally push changes to heroku.

## Project setup
First clone Liantichess
```
git clone --recursive https://github.com/SriMethan/liantichess.git
cd liantichess
```
Install necessary dependencies and Compile files
```
pip3 install -r requirements.txt --user // Install python requirements
yarn install                            // Install node requirements
yarn dev                                // Compile typescript files to javascript
yarn md                                 // Compile md files to html
```

## Start server
```
python3 server/server.py
```
Then open http://127.0.0.1:8080/ in your browser.