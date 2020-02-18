### Backend

For hot reloading, use nodemon.

```bash
$ yarn dev
```

There is a precommit hook that will block commits that fail to meet the style guide. To fix style errors, use standard. 

```bash
$ yarn lint --fix
```

### Frontend

The frontend is built on [Preact](https://preactjs.com/) and [Cirrus](https://spiderpig86.github.io/Cirrus/). 

All of the frontend code is in `/client`. To automatically watch the directory for changes, use the `watch` command. 

```bash
$ yarn watch
```