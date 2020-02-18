## Environment

You should copy the `.env.example` to `.env`. 

```bash
$ cp .env.example .env
```

Note that the `RCTF_TOKEN_KEY` should be a base64 encoded string of length 32 bytes. You can generate one with the following command.  

```bash
$ openssl rand -base64 32
j9qpC+J9lrvx/F7uQ9wGKawhzfPyPb1aM+JPeLfsFX8=
```

## Database

The application is built on a PostgreSQL database. You should add the appropriate connection string in `.env`. Then run the following command to setup the database. 

```bash
$ yarn run migrate up
```

## Problem Data

To build, simply copy the exported directory from [rDeploy](https://github.com/redpwn/rdeploy) to `config.rDeployDirectory` (defaults to `.rdeploy`). 

```bash
$ cd rdeploy
$ python main.py build
$ cp -r export ../rctf/.rdeploy
```