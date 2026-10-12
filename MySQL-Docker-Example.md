## MySQL Example Docker Setup
This setup gives you:
- An instance of Krampus
- A MySQL database instance as the backend
- Authenticated sync, and an auth token you can use with `krampusctl` to apply rules

This setup _doesn't_ give you:
- TLS termination for HTTPS (which is needed for Santa, even on localhost)
- You'll need to make sure your test Mac trusts any self-signed certificates you create for this

> [!IMPORTANT]
> This setup is not suitable for production use.

```yaml
services:
  krampus:
    build:
        context: ./
    restart: on-failure
    container_name: krampus
    environment:
      SYNC_SECRET: MySuperSecretSyncSecret
      CTL_SECRET: MySuperSecretCTLSecret
      PYTHONUNBUFFERED: 1
      MYSQL_HOST: mysql
      DB_NAME: krampus
      MYSQL_USER: krampus
      MYSQL_PW: supmark
    links:
      - mysql
    ports:
      - "8000:8000"
  mysql:
    image: mysql:8.4
    restart: on-failure
    container_name: krampus_db
    environment:
      MYSQL_DATABASE: krampus
      MYSQL_USER: krampus
      MYSQL_PASSWORD: supmark
      MYSQL_RANDOM_ROOT_PASSWORD: "true"
    volumes:
      - local_mysqldata:/var/lib/mysql

volumes:
  local_mysqldata:
```