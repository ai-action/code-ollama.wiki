## Install

Install [Docker](https://docs.docker.com/engine/install/):

```sh
brew install --cask docker
```

Download the [image](https://hub.docker.com/r/searxng/searxng):

```sh
docker pull searxng/searxng
```

## Run

Start a new container:

```sh
docker run -d --name searxng -p 8080:8080 searxng/searxng
```

When requesting JSON, you will receive a `403 Forbidden` error:

```sh
curl 'http://localhost:8080/search?q=test&format=json'
```

This is because you need to enable it in settings:

```bash
SECRET_KEY=$(openssl rand -hex 32)

cat > settings.yml <<EOF
use_default_settings: true

server:
  secret_key: "$SECRET_KEY"
  bind_address: "0.0.0.0"
  port: 8080

search:
  formats:
    - html
    - json
EOF
```

Copy `settings.yml` into the container:

```sh
docker cp settings.yml searxng:/etc/searxng/settings.yml
```

Then restart the container:

```sh
docker restart searxng
```

Now you can update the `searxngBaseUrl` via `/search` command or `~/.code-ollama/config.json`:

```
http://localhost:8080
```

## Stop

Stop and remove the container:

```sh
docker rm -f searxng
```
