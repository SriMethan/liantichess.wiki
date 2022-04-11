## Prerequisites
- [gitpod.io login](https://gitpod.io/login) with GitHub. <br/>
Also make sure to give gitpod permission so that you can make edits in a GitHub repository by going [here](https://gitpod.io/integrations) and clicking on the three dots along side GitHub and editing and updating Permissions.

## Project setup
You can open the repository in gitpod by attaching the repository url to `https://gitpod.io/#`. For Liantichess the url would be:

[`https://gitpod.io/#https://github.com/SriMethan/Liantichess`](https://gitpod.io/#https://github.com/SriMethan/Liantichess)

gitpod lets you configure one off initializing tasks and tasks that should be run on each startup.

The project comes with the necessary gitpod config files that instruct gitpod to install dependencies, mongodb and other necessary commands to run Liantichess.

Once you open gitpod, gitpod will automatically start building the dependencies and start MongoDb.

For the first time the server won't start as the installation will be still ongoing. So wait for the installation to finish and in the `Run Server` terminal tab type `./startserver.sh` and now the server will start ok.

You can also set the server URI with [gitpod variables](https://gitpod.io/variables). Create a variable `LIANITCHESS_URI` and set it to the web page URL as opened by gitpod for the server, without the trailing slash and change protocol to `http` instead of `https`. The `startserver.sh` script will export this variable as URI so that redirect for oauth will be correct.

Example `LIANTICHESS_URL` : `http://8080-amber-reindeer-qu3afegt.ws-eu25.gitpod.io`