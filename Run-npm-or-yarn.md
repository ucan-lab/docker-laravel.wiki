## npm install

```bash
$ docker-compose exec web npm install
$ docker-compose exec web npm run dev
```

or

```bash
$ make npm
$ make npm-dev
```

## yarn install

```bash
$ docker-compose exec web yarn
$ docker-compose exec web yarn dev
```

or

```bash
$ make yarn
$ make yarn-dev
```

## Supplement

Node.js in the container is very slow so you should use local ones...
