A set of `.env` files are required to run the application. Create files mentioned in the headings and copy contents to created files.

# `/.env`

Environmental variables in the root are for `docker-compose` and database for within docker container, not to be mixed up with the locally run database instance.

```sh
POSTGRES_USER=<username>
POSTGRES_PASSWORD=<password>
POSTGRES_DB=<database_name>
```

# `/frontend/.env.local`

URL for the backend.

```sh
REACT_APP_BACKEND=http://localhost:5000
```

# `/frontend/cypress.env.json`

TMC credentials for running cypress-tests.

```json
{
  "tmcusername": "<username>"
  "tmcpassword": "<password>"
}
```

# `/backend/.env`

```sh
CLIENT_ID=<client_id>
CLIENT_SECRET=<secret_key>

SECRET_KEY=<secret_key>
JWT_SECRET=<jwt_secret>

TMCUSERNAME=<username>
TMCPASSWORD=<password>
TMCUSERID=<user_id>

MAIL_SERVER=<mail server address>
MAIL_PORT=<mail port>
MAIL_USE_TLS=<TRUE or FALSE>
MAIL_USERNAME=<mail username or None>
MAIL_PASSWORD=<mail password or None>
MAIL_SENDER=<sender address>

DATABASE_URL=postgresql://<POSTGRES_USER>:<POSTGRES_PASSWORD>@postgres-db:5432/<POSTGRES_DB>
```

- `CLIENT_ID`: for communication with TMC API
- `CLIENT_SECRET`: for communication with TMC API
- `SECRET_KEY`: for communication between backend and frontend
- `JWT_SECRET`: for communication between backend and frontend
- `TMCUSERNAME`: for backend tests
- `TMCPASSWORD`: for backend tests
- `TMCUSERID`: for backend tests
- `MAIL_SERVER`: mail server address. If sending via Gmail, address is smtp.googlemail.com
- `MAIL_PORT`: email port, usually 25, 587, or 465 with SMTP <sup>[1]</sup>
- `MAIL_USE_TLS`: enable/disable Transport Layer Security
- `MAIL_USERNAME`: If sending via Gmail, Google account username
- `MAIL_PASSWORD`: If sending via Gmail, [Gmail application password](https://support.google.com/accounts/answer/185833?hl=en)
- `MAIL_SENDER`: Sender address, visible in receiver's inbox
- `DATABASE_URL`: for communication with database

Another `DATABASE_URL` commented could be helpful when using a local database. That way another row is for docker and another for local development.

<sup>[1]</sup>: [https://www.siteground.com/tutorials/email/protocols-pop3-smtp-imap/](https://www.siteground.com/tutorials/email/protocols-pop3-smtp-imap/)