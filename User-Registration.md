Unless it's the first account to be created, all new user accounts have to be manually enabled by a user with the admin role (through `/settings/users` on the web app).

It is possible to disable the registration form by setting the `ENABLE_USER_REGISTRATION` environment variable to `0`.

_Note_: Do **not** disable user registration before creating the first admin account. You won't be able to sign up at all. Set the environment var after the admin account has been created