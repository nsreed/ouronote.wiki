Replace "[my-app]" with the name of your heroku app.

```bash
yarn install
yarn build:all:prod
yarn postinstall
cd app-server
heroku container:push web --app [my-app]
heroku container:release web --app [my-app]
```

IF you get `Error: docker push exited with Error: 1` when running the heroku push or release
then you also have to tell Heroku to login as well using this command:
```bash
heroku container:login
```

The old way (ignore this)
```bash
ng build log --configuration production
ng build demo --configuration production
docker-compose build
heroku container:push web --app [my-app]
heroku container:release web --app [my-app]
```
