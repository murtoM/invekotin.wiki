# Environment file

There is a need for an environment file for development environment to start. Create a file named `.env` into your project root directory and populate it with development definitions:

```
APP_PORT=3000
MONGO_PORT=27017
MONGO_USERNAME=root
MONGO_PWD=password
MONGO_DB_NAME=invekotin-db
MONGO_HOST=invekotin-mongodb
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=password
MONGO_INITDB_DATABASE=invekotin-db
SESSION_SECRET=wNq1533AQRW9PDdn4CXh4zHsxJ00ZQGb
SESSION_SECURE_COOKIES=false
```

*Note: These values are not safe to be used in production*