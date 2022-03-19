## Prerequisites
- [gitpod.io login](https://gitpod.io/login) with GitHub. <br/>
Also make sure to give gitpod permission so that you can make edits in a GitHub repository by going [here](https://gitpod.io/integrations) and clicking on the three dots along side GitHub and editing and updating Permissions.

## Project setup
You can open the repository in gitpod by attaching the repository url to `https://gitpod.io/#`. For Liantichess the url would be:

[`https://gitpod.io/#https://github.com/SriMethan/Liantichess`](https://gitpod.io/#https://github.com/SriMethan/Liantichess)

gitpod lets you configure one off initializing tasks and tasks that should be run on each startup.

The project comes with the necessary gitpod config files that instruct gitpod to install dependencies, but this config file isn't enough to start Mongodb and the server. Hence to allow that add the following files to your repository to support gitpod.

1. `.gitpod.yml`
```yml
image:
  file: Dockerfile
tasks:
  - name: Install Dependencies
    init: . install.sh
  - name: Run MongoDb
    command: mongod
  - name: Run Server
    command: . startserver.sh
```
2. `Dockerfile`
```dockerfile
FROM gitpod/workspace-full

# Install MongoDB
# Source: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu-tarball/#install-mongodb-community-edition
RUN mkdir -p /tmp/mongodb && \
    cd /tmp/mongodb && \
    wget -qOmongodb.tgz https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-ubuntu2004-5.0.2.tgz && \
    tar xf mongodb.tgz && \
    cd mongodb-* && \
    sudo cp bin/* /usr/local/bin/ && \
    rm -rf /tmp/mongodb && \
    sudo mkdir -p /data/db && \
    sudo chown gitpod:gitpod -R /data/db
```
3. `install.sh`
```sh
pip3 install -r requirements.txt --user
yarn install
yarn dev
yarn md
```
4. `startserver.sh`
```sh
eval $(gp env -e)
export URI=$LIANTICHESS_URI
python3 server/server.py
```
5. Add the following lines to the [`.gitignore` file after line 18](https://github.com/SriMethan/Liantichess/blob/master/.gitignore#L18).
```.gitignore
!install.sh
!startserver.sh
```

One these changes are made open gitpod as mentioned earlier and gitpod will build the dependencies and start Mongodb.

For the first time the server won't start as the installation will be still ongoing. So wait for the installation to finish and in the `Run Server` terminal tab type `./startserver.sh` and now the server will start ok.

You can also set the server URI with [gitpod variables](https://gitpod.io/variables). Create a variable `LIANITCHESS_URI` and set it to the web page URL as opened by gitpod for the server, without the trailing slash and change protocol to `http` instad of `https`. The startserver script will export this variable as URI so that redirect for oauth will be correct.

Example `LIANTICHESS_URL` : `http://8080-amber-reindeer-qu3afegt.ws-eu25.gitpod.io`