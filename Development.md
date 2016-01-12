To build the application: `gradlew stage`

To boot the application in a local environment, it's necessary to define the necessary environment variables.

As such, you can define those variables in the system, manually or by other means, and boot up like a normal java application.
The best way is to put a .env file in the root of the project and just run the application from the Heroku toolbelt:

Non-Windows:
`> heroku local`

Windows:
`> heroku local -f Procfile.windows`

Sample:
```
MONGO_DB_HOST=
MONGO_DB_PORT=
MONGO_DB_NAME=
MONGO_DB_USER=
MONGO_DB_PASS=