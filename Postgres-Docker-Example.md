## Postgres Example Docker Setup
This setup gives you:
- An instance of Krampus
- A Postgres database instance as the backend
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
      POSTGRES_HOST: psql
      DB_NAME: krampus
      POSTGRES_USER: krampus
      POSTGRES_PW: supmark
    links:
      - psql
    ports:
      - "8000:8000"
  psql:
    image: postgres:latest
    restart: on-failure
    environment:
      POSTGRES_USER: krampus
      POSTGRES_PASSWORD: supmark
      POSTGRES_DB: krampus
    expose:
      - 5432
    volumes:
      - local_pgdata:/var/lib/postgresql

volumes:
  local_pgdata:
```