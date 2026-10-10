## Server Environment Variables
This page details the environment variables that can be used to configure the Krampus server at runtime.


### General Environment Variables
|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `SYNC_SECRET` | n/a | A secret string that clients must provide as the value for the `Krampus-Auth` HTTP header. If unset, no authentication is required for syncing. |
| `CTL_SECRET` | A secret string that `krampusctl` must provide as the value for the `Krampus-Auth` HTTP header. If unset, no authentication is required for updating rules via the API. |  |
| `PUB_SUB_TOPIC_ID` | n/a | Google Cloud Pub/Sub topic name to forward client events to. Defaults to empty. |
| `PUB_SUB_PROJ_ID` | n/a | Name of the Google Cloud project that your Pub/Sub topic is in. |
| `GCP_PROJ_ID` | n/a | |
| `KRAMPUS_EVENT_HANDLER_FULL` | n/a |  |
| `KRAMPUS_EVENT_HANDLER_SUMMARY` | n/a |  |
| `MIN_CLEAN_SYNC_DAYS` | n/a |  |
| `MAX_CLEAN_SYNC_DAYS` | n/a |  |
| `BATCH_SIZE` | n/a |  |
| `SLACK_WEBHOOK` | n/a |  |
| `SLACK_WEBHOOK` | n/a |  |


### Postgres-specific Environment Variables

### MySQL-specific Environment Variables