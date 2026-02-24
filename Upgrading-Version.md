To update Meelo, you have to:

- Edit the `TAG` environment variable in the `.env` file
- Run `docker compose stop && docker compose pull && docker compose up -d`

The values of `TAG` can be one of the following:

- `latest` (recommended): the latest pinned release version
- `vX.X.X`: a pinned version. you can find the available versions [here](https://github.com/Arthi-chaud/Meelo/releases)
- `edge`: this tag provides the latest bug fixes and features but can also introduce bugs. See this as an _experimental_ version

> [!WARNING]  
> Always check for breaking changes on the release notes when upgrading !
>
> Also please note that it usually **won't be possible to downgrade** (e.g. from 3.10 to 3.9) because of the database migration system