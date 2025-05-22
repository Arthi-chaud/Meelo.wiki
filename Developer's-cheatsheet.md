Hey, wanna contribute to Meelo and write some code? Wow, thanks! 

This wiki page should contain all the info you need to setup a development instance of Meelo and run tests locally.

If you need help, open a discussion [here](https://github.com/Arthi-chaud/Meelo/discussions/categories/q-a)

# Development Instance

We use `docker compose` to set up an instance locally. The development instance have hot-reload reloaded: whenever source code changes, the related service restarts.

To set it up, at the root of the cloned repository:

- Copy `.env.example` to `.env`
- Fill in the variables
  - Set `PUBLIC_URL` to `http://localhost:5000`
- Run `docker compose -f docker-compose.dev.yml up --build`

It may take some time to start, please be patient.

# Run tests

To run tests for a specific service, first `cd` to the service's directory (e.g. `cd ./scanner` for the scanner)

## Scanner

```
# All tests
go test ./...
# Tests in a directory (e.g. internal.parser)
go test ./internal/parser
```

Find some guidelines to write tests [here]

## Server

You need to set some env variables and some Docker containers. 

Create a `.env` file in the `server/` directory, with this content:
```
POSTGRES_USER=meelo
POSTGRES_PASSWORD=meelo
POSTGRES_DB=meelo
DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@localhost:5432/${POSTGRES_DB}?schema=public
```

Run the following command once before you start working. It relies on Docker to set up a `postgres` container.

```
yarn test:setup
```

To run the tests:
```
# Run all tests
yarn test
# Run tests in a directory (e.g. parser)
yarn test src/parser
```

When you are done, you can run the following command to stop and remove the database:
```
yarn test:teardown
```

# Matcher

Create a `.env` file and define the following variables (More info [here](https://github.com/Arthi-chaud/Meelo/blob/8ce73e99208d7068082511913b2819fce4d12b3a/matcher/README.md?plain=1#L15)):
- `GENIUS_ACCESS_TOKEN`
- `DISCOGS_ACCESS_TOKEN`

To run the tests, install the dependencies and run:

```
python3 -m tests
```
