[krampusctl](https://github.com/kaiobendrauf/krampus/blob/main/krampusctl.py) is a script that lets you setup and update the rules and hostconfigs stored by Krampus. 

# Command Line Arguments

Note that only one of the following commands can be used at a time: `--apply`, `--add`, `--edit_fields`, `--edit_rows`, `--delete`, `--delete_multiple`.
|	Name	| Alias | Type | Default Value | Description	|
|-----------|------|------|----------------|-------------|
|`--apply` | '-a' | str | n/a | Path to configuration file containing rules and/or hostconfigs. For each top level key (which corresponds to one table/collection in the database), the data from this file will be applied so that the relevant table/collection in the database will contain data exactly matching this file.|
|`--add` | n/a | str | n/a | Path to configuration file containing rules and/or hostconfigs. All rules/hostconfigs from this file will be added to the database. Assumes no conflict for any given `row_id`.|
|`--edit_fields` | n/a | str | n/a | Path to configuration file containing (potentially incomplete) rules and/or hostconfigs. All given rules and hostconfigs must contain a `row_id`. Updates the given fields at that `row_id`.|
|`--edit_rows` | n/a | str | n/a | Path to configuration file containing rules and/or hostconfigs. All given rules and hostconfigs must contain a `row_id`. Updates the given row at the specified `row_id`.|
|`--delete` | `-d` | str | n/a | Path to configuration file containing (potentially incomplete) rules and/or hostconfigs. For each rules/hostconfigs, a match will be found and deleted from the database. Assumes only one match will be found per rules/hostconfigs.|
|`--delete_multiple` | n/a | str | n/a | Path to configuration file containing (potentially incomplete) rules and/or hostconfigs. For each rules/hostconfigs, all matches will be found and deleted from the database.|
|`--limit` | '-l' | int | 50 | Determines the max batch size when reading from the Krampus database. Relevant for `--apply` and `--output` commands.|
|`--output_yaml` | '-o' | str | n/a | A path to write the contents of the `rules` and `hostconfigs` databases into. Will run after applying any other commands.|
|`--server` | `-s` | str | http://0.0.0.0:8000 | Krampus server url. |

# Environment Variables
| Name | Description |
|------|-------------|
| `CTL_SECRET` | If you've set `CTL_SECRET` on the Krampus server-side in order to authenticate requests against the Krampus API, you need to provide that same secret here. The value you provide for `CTL_SECRET` is added as the value for the `Krampus-Auth` header in every request `krampusctl` sends. |
| `AUTH_HEADER_NAME` | Specifies the name of a custom auth header to send with every `krampusctl` request. Used in conjunction with `AUTH_HEADER_VALUE` below. This can be useful if your Krampus instance is behind e.g. GCP Identity-Aware Proxy. |
| `AUTH_HEADER_VALUE` | Specifies the value of the custom auth header you've named with `AUTH_HEADER_NAME` to send with every `krampusctl` request. |

# Configuration Files
Several of the command line arguments for krampusctl require a YAML-formatted configuration file. These can be configured as follows:

### Top Level Keys
|	Name	| Type | Required | Description	|
|-----------|------|----------------|-------------|
| rules | list | no | a list of rules |
| hostconfigs | list | no | a list of hostconfigs |

### rules and hostconfigs
Each rule and each hostconfig is a dictionary. It contains the key and value pairs of a santa rule / hostconfig, with three additional optional keys.
|	Name	| Type | Required | Description	|
|-----------|------|----------------|-------------|
| any key from a santa rule/hostconfig | see santa documentation | see santa documentation | see santa documentation |
| row_id | varies based on database implementation | no | the row_id of the data in Krampus' database |
| targets | list of str | no | a list of targets for the rule/hostconfig. each string can be a machine_id, a primary_user, a primary_user_group or "all". defaults to "all" if no target is set. applied before exclusions. only targeted machines will receive the rule/hostconfig, unless excluded. |
| exclusions | list of str | no | a list of exclusions for the rule/hostconfig. each string can be a machine_id, a primary_user, a primary_user_group or "all". applied after targets. excluded machines will not receive the rule/hostconfig, even if targeted.  |

Note that targets are applied before exclusions, so if a machine is targeted (eg because all computers are targeted) and also excluded (eg by machine_id), the rule/hostconfig will not be sent to this machine.
Each machine can only receive one hostconfig per sync, so should only be targeted (and not excluded) once across all hostconfigs.


