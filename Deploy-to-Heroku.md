First we use yarn to download all the packages:

```bash
npm install
```

Once the packages are available, we can use yarn to run the NPM build commands.

This will set up a docker container for deploying to Heroku.

```bash
npm run build:all:prod
npm run postinstall
```

Now with the docker container ready to deploy, we can push it to Heroku.

Note: Replace "[my-app]" with the name of your Heroku app name.
(This is configured as part of creating a dyno to host a docker image on Heroku)

```bash
cd app-server
heroku container:push web --app [my-app]
heroku container:release web --app [my-app]
```

If you get `Error: docker push exited with Error: 1` when running the Heroku push or release commands...
You also have to tell Heroku to login as well using this command:

```bash
heroku container:login
```

Your barring any errors, your Heroku instance should be properly updated!

----

The old way (ignore this)
```bash
ng build log --configuration production
ng build demo --configuration production
docker-compose build
heroku container:push web --app [my-app]
heroku container:release web --app [my-app]
```
