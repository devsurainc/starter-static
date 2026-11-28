# Static site starter for Devsura

A small Static site app, ready to deploy on [Devsura](https://devsura.com). It listens on port 8080 and has a Dockerfile and a `sura.toml`.

## Deploy

Pick **Static site** under "Start from" when you create an app on Devsura, or:

```sh
git clone https://github.com/devsurainc/starter-static my-app
cd my-app
sura deploy
```

Connect the repo to your app (its Config tab) and every push deploys.

## Run it locally

```sh
docker build -t my-app . && docker run -p 8080:8080 my-app
```

Then open http://localhost:8080.
