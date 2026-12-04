
## MPS Configuration

The `.env` variables set have priority and overwrite the corresponding `.mpsrc` variables.

| `.env` Variable Name            | `.mpsrc` Variable Name       | Default                           | Description                                                                       |
| :-------------------------------| :----------------------------| :---------------------------------| :-------------------------------------------------------------------------------- |
| MPS_VAULT_ADDRESS               | vault_address                |`http://vault:8200` or `http://localhost:8200`| Address of where the vault is hosted                                   |
| MPS_GENERATE_CERTS              | generate_certificates        |`true`                             | Enables/Disables generation of self signed certificates based on MPS_COMMON_NAME  |
| MPS_COMMON_NAME                 | common_name                  |`localhost`                        | Common Name of MPS server. May be an IP or FQDN. Used when generating self-signed CIRA certificate.     |
| MPSPORT                         | port                         |`4433`                             | CIRA connection port to listen on                                                 |
| MPSWEBPORT                      | web_port                     |`3000`                             | Web API port to listen on                                                         |
| MPS_DEBUG                       |                              |`true`                             | NOT USED                                                                          |
| MPS_WEB_ADMIN_USER              | web_admin_user               |No Value                           | Username for Sample Web UI and API authentication                                 |
| MPS_WEB_ADMIN_PASSWORD          | web_admin_password           |No Value                           | Password for Sample Web UI and API authentication                                 |
| MPS_HTTPS                       |                              |`true`                             | Specifies whether or not to enable https                                          |
| MPS_TLS_OFFLOAD                 |                              |`false`                            | NOT USED                                                                          |
| MPS_LOG_LEVEL                   |                              |`info`                             | Controls the level of logging provided in the service. Options are (in order of increasing detail): `error`, `warn`, `info`, `verbose`, `debug`, and `silly`. |
| MPS_JWT_EXPIRATION              | jwt_expiration               |`1440`                             | The default expiration in minutes for the JWT Token. Default is 24 hours.         |
| MPS_JWT_SECRET                  | jwt_secret                   |No Value                           | Secret used for generating a JWT Token. IMPORTANT: This must match the `secret` in your `Kong.yaml` file for the jwt plugin configuration. |
| MPS_JWT_ISSUER                  | jwt_issuer                   |`9EmRJTbIiIb4bIeSsmgcWIjrR6HyETqc` | The issuer that will be populated in the token. This is a not considered a secret. IMPORTANT: This must match the `key:` property in the `Kong.yaml` file for the jwt plugin configuration. |
| MPS_MQTT_ADDRESS                | mqtt_address                 |No Value                           | Address of where the mqtt broker is hosted. Mqtt container is named `mosquitto` and is open to port `8883`. Thus unless setting are changed the value should be either empty (off) or `mqtt://mosquitto:8883` (on) |
| MPS_COUNTRY                     | country                      | `US`                              | Country for Self-Signed Certificate                             |
| MPS_COMPANY                     | company                      | `NoCorp`                          | Company for Self-Signed Certificate                             |
| MPS_WEB_AUTH_ENABLED            | web_auth_enabled             | `true`                            | MPS provides a simple auth using `web_admin_user` and `web_admin_password`. Set web_auth_enabled to `false` to disable this auth mechanism.  |
| MPS_VAULT_TOKEN                 | vault_token                  | `myroot`                          | Token used to access the vault                                  |
| MPS_SECRETS_PATH                | secrets_path                 | `secret/data/`                    | Path for where secrets are stored in the vault                  |
| MPS_SECRETS_PROVIDER            | secrets_provider             | `vault`                           | Secret provider used (`vault`)                                  |
| MPS_CERT_FORMAT                 | cert_format                  | `file`                            | Format to store certificates to Vault                           |
| MPS_DATA_PATH                   | data_path                    | `../private/data.json`            | File path to store Vault data locally                           |
| MPS_CERT_PATH                   | cert_path                    | `../private`                      | File path to store certificates in Vault locally                |
| MPS_CORS_ORIGIN                 | cors_origin                  | `*`                               | (NOT USED) Allowed origin for CORS policy                       |
| MPS_CORS_HEADER                 | cors_header                  | `*`                               | (NOT USED) Allowed headers                                      |
| MPS_CORS_METHODS                | cors_methods                 | `*`                               | (NOT USED) Allowed methods                                      |
| MPS_DB_PROVIDER                 | db_provider                  | `postgres`                        | Database provider used (`postgres`, `nosql`)                    |
| MPS_CONNECTION_STRING           | connection_string            | `postgresql://<USERNAME>:<PASSWORD>@localhost:5432/mpsdb?sslmode=no-verify` | The database connection string          |
| MPS_INSTANCE_NAME               | instance_name                | `localhost`                       | Value used to record and address specific mps instances. (i.e containerIp in k8s) |
| MPS_TLS_CONFIG                  | mps_tls_config               |                                   | Used only if `generate_certificates = false` Cert settings for CIRA connection    |
| MPS_WEB_TLS_CONFIG              | web_tls_config               |                                   | NOT USED                                                        |
| MPS_REDIRECTION_EXPIRATION_TIME | redirection_expiration_time  | `5`                               | Default expiration for redirection token                        |
| MPS_CONSUL_ENABLED              | consul_enabled               | `false`                           | Enable/disable use of Consul for centralized configuration      |
| MPS_CONSUL_HOST                 | consul_host                  | `localhost`                       | Address of where Consul is hosted                               |
| MPS_CONSUL_PORT                 | consul_port                  | `8500`                            | Consul Port to listen on                                        |
| MPS_CONSUL_KEY_PREFIX           | consul_key_prefix            | `MPS`                             | Default prefix key for Consul data structure                    |

### CIRA Certificate Settings

These settings control the certificate MPS presents on the CIRA port. Set them in the `.env` file or in the `.mpsrc` file, inside `mps_tls_config`. The `.env` variable has priority, as for the settings above. See [AMT 22 Support and Mixed Fleets](../../Deployment/amt22Support.md#mps-certificate-key-size) for how to use them.

| `.env` Variable Name | `.mpsrc` Variable Name (in `mps_tls_config`) | Default | Description |
| :-------------------------------------------| :----------------------------| :-------| :---------- |
| MPS_MPS_TLS_CONFIG__MPS_CERT_KEY_SIZE       | mps_cert_key_size            | `4096`  | RSA key size of the leaf certificate: `2048`, `3072` or `4096`. The root certificate is always 3072-bit. Intel® AMT 22 refuses 2048. Intel® AMT 12 refuses 3072. |
| MPS_MPS_TLS_CONFIG__MPS_CERT_REISSUE_ENABLED | mps_cert_reissue_enabled    | `false` | When `true`, MPS replaces the stored leaf at startup if its size differs from `mps_cert_key_size`, under the existing root. When `false`, MPS never replaces a stored leaf. |
| MPS_MPS_TLS_CONFIG__LEGACY_COMPATIBLE_CIPHERS | legacy_compatible_ciphers  | `true`  | When `true`, adds the `AES128-GCM-SHA256` cipher at the end of the cipher list so Intel® AMT 12 can connect. |

### Device power-state cache

MPS can keep the last known power state of each connected device and return it with the device records from the Devices API. This lets you read the power state of a whole fleet with one `GET /api/v1/devices` request instead of querying every device individually.

When the cache is enabled, each device record includes three read-only fields:

| Field | Description |
| :--- | :--- |
| `powerState` | Last known AMT power state, for example `2` (on) or `8` (off). These are the same values that `GET /api/v1/amt/power/state/{guid}` returns as `powerstate`. |
| `osPowerSavingState` | Last known OS power saving state. `0` means the state could not be read. |
| `powerStateUpdatedAt` | Time the cached read started. |

The cache is **disabled by default**.

!!! important "Database migration required before enabling the cache"
    Existing PostgreSQL deployments must apply the [database migration](../../Deployment/upgradeVersion.md#upgrade-to-241-nov-26-from-228-sep-25-or-later) before setting `power_state_cache_enabled` to `true`. The migration is not needed while the cache stays disabled.

#### Enable or disable the cache

Set `MPS_POWER_STATE_CACHE_ENABLED` in the `.env` file, or `power_state_cache_enabled` in `.mpsrc`, then restart MPS. MPS reads the setting only at startup.

```sh title=".env"
MPS_POWER_STATE_CACHE_ENABLED=true
```

To disable all cache refresh operations and cache writes, set the value to `false` and restart MPS.

Use the same value for `power_state_cache_enabled` on every MPS instance.

#### Settings

| `.env` Variable Name | `.mpsrc` Variable Name | Default | Description |
| :--- | :--- | :--- | :--- |
| MPS_POWER_STATE_CACHE_ENABLED | power_state_cache_enabled | `false` | Turns the device power-state cache on or off. Set to `true` to enable the cache. The settings below apply only when it is enabled. |
| MPS_POWER_STATE_REFRESH_INTERVAL | power_state_refresh_interval | `300` | Minimum time in seconds between background readings of a device while it stays connected. Valid values are `30` to `86400`, or `0` to turn off background refresh only. |
| MPS_POWER_STATE_REFRESH_JITTER | power_state_refresh_jitter | `60` | Maximum random delay in seconds before the first reading after a device connects. It spreads the load when many devices reconnect at once. Use `0` or a positive whole number. |
| MPS_POWER_STATE_MAX_CONCURRENT | power_state_max_concurrent | `20` | Maximum number of background readings in progress at the same time for each MPS instance. Valid values are `1` to `500`. |

An invalid value is replaced by the default and a warning is written to the MPS log.

#### Behavior

| Cache state | What MPS does | What the Devices API returns |
| :--- | :--- | :--- |
| **Enabled** | Reads the power state of each connected device in the background, no more often than the refresh interval. Each time a device connects, it is read once after the jitter delay, however recent its last reading is. Also updates the cached value after a successful live power-state request and after a successful power action. | The last cached values and the time the read started. The three fields are `null` for a device until a successful reading has been cached for it. On MongoDB, a device record created by an MPS version earlier than v2.38.0 does not contain the fields until then. |
| **Disabled** (default) | Does not read device power state in the background and does not write to the cache. Live power-state requests and power actions work as usual. | `null` for all three fields, including for devices that have values stored from an earlier time when the cache was enabled. |
| **Re-enabled** | Resumes background readings as each device reconnects. | The previously stored values with their original `powerStateUpdatedAt`, until each device is read again. |

Disabling the cache does not delete stored values. They are hidden while the cache is disabled and are returned again when it is re-enabled.

Setting `power_state_refresh_interval` to `0` turns off only the background readings. The cached value is still updated after live power-state requests and power actions.

#### Data freshness

The cached values are the last successful reading, not a live query. Use `powerStateUpdatedAt` to decide whether a value is recent enough for your purpose, and use `GET /api/v1/amt/power/state/{guid}` when you need the current state of a single device.

- **Changes are picked up at the next reading.** A power state that changes and changes back within one refresh interval may not be recorded.
- **Background readings depend on CIRA keepalives.** Frequent traffic on a device's CIRA tunnel, such as repeated API requests, can delay its keepalives and therefore delay background readings. The configured interval is a minimum and does not guarantee freshness.
- **After a power action**, MPS reads the device immediately. A device that is still shutting down or starting can be recorded in its earlier state until the next background reading.
- **Right after a live request or power action**, the cache is updated after the API response is returned. A device-list request sent immediately afterwards can still return the previous value.
- **Disconnected devices** keep their last cached value and timestamp. They are read again after they reconnect.
- **When a reading fails**, the device keeps its previous value and timestamp. MPS retries less often after repeated failures, and waits at most 24 hours between attempts.
- **When a reading times out**, MPS stops background readings for that device until it reconnects. Successful live power-state requests can still update the cache.
- **After the cache is re-enabled**, a value can be older than the period in which the cache was disabled. The timestamp is the only indication.
