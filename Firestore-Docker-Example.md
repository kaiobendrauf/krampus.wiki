## Firestore Example Docker Setup
This setup gives you an instance of Krampus, backed by a Firestore database named `krampus` in a GCP project named `my-test-project`.

You should supply your own Firestore database name, GCP project name, and a Service Account key for a Service Account with (at least) `roles/datastore.user` in your GCP project.

> [!WARNING]
> Service Account Keys should be considered sensitive, and handled with care.
> A leaked Service Account Key can be used to incur spend on your GCP projects. Please use them sparingly.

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
      PYTHONUNBUFFERED: 1
      GCP_PROJ_ID: "my-test-project"
      DB_NAME: "krampus"
      GOOGLE_APPLICATION_CREDENTIALS: "/run/secrets/service_account_key"
      KRAMPUS_EVENT_HANDLER_SUMMARY: True
    ports:
      - "8000:8000"
    secrets:
      - service_account_key

secrets:
  service_account_key:
    file: /path/to/service/account/key.json
```