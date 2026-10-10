This page details the environment variables that can be used to configure the Krampus server at runtime.


## General Environment Variables
|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `SYNC_SECRET` | n/a | A secret string that clients must provide as the value for the `Krampus-Auth` HTTP header. If unset, no authentication is required for syncing. |
| `CTL_SECRET` | n/a |A secret string that `krampusctl` must provide as the value for the `Krampus-Auth` HTTP header. If unset, no authentication is required for updating rules via the API. |
| `MIN_CLEAN_SYNC_DAYS` | n/a |  |
| `MAX_CLEAN_SYNC_DAYS` | n/a |  |
| `BATCH_SIZE` | n/a |  |



## Database Environment Variables

### Postgres-specific Environment Variables
|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `test` | n/a | |

### MySQL-specific Environment Variables
|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `test` | n/a | |

### Firestore-specific Environment Variables
|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `GCP_PROJ_ID` | n/a | |

## Event Handler Environment Variables

### Pub/Sub-specific Environment Variables

|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `PUB_SUB_TOPIC_ID` | n/a | Google Cloud Pub/Sub topic name to forward client events to. Defaults to empty. |
| `PUB_SUB_PROJ_ID` | n/a | Name of the Google Cloud project that your Pub/Sub topic is in. |

### Database Event Handling-specifc Environment Variables
Some database integrations allow events to be handled directly by Krampus, and stored in the existing database. 
|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `KRAMPUS_EVENT_HANDLER_FULL` | n/a |  |
| `KRAMPUS_EVENT_HANDLER_SUMMARY` | n/a |  |

|	Database	| Stores Full Events | Stores Event Summaries	|
|-----------------------|--------|----------------------|
| Postgres | no | yes |
| MySQL | no | yes |
| Firestore | yes | yes |

