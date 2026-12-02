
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

### Device power-state cache

The device power-state cache is **disabled by default**. Set `power_state_cache_enabled` to `true` to turn it on. MPS reads the setting at startup, so restart MPS after changing it.

When the cache is enabled, MPS refreshes the cached power state of connected devices when their CIRA keepalives arrive and the refresh interval has elapsed. The device API returns `powerState`, `osPowerSavingState`, and `powerStateUpdatedAt` as server-owned fields. They describe the last successfully cached observation. `powerStateUpdatedAt` records when that read started, not when the device changed state or the database write completed. A failed background refresh leaves the cached values and timestamp unchanged.

| `.env` Variable Name | `.mpsrc` Variable Name | Default | Description |
| :--- | :--- | :--- | :--- |
| MPS_POWER_STATE_CACHE_ENABLED | power_state_cache_enabled | `false` | Turns the device power-state cache on or off. Only `true` enables it; any other value leaves it off. Requires an MPS restart to take effect. The settings below apply only when this is `true`. |
| MPS_POWER_STATE_REFRESH_INTERVAL | power_state_refresh_interval | `300` | Minimum delay in seconds after a successful background refresh before another becomes eligible. Set to `0` to disable background refresh; otherwise use an integer from `30` to `86400`. |
| MPS_POWER_STATE_REFRESH_JITTER | power_state_refresh_jitter | `60` | Maximum initial delay in seconds after a device connects. Use a nonnegative integer. The first keepalive after this delay makes the device eligible for refresh. |
| MPS_POWER_STATE_MAX_CONCURRENT | power_state_max_concurrent | `20` | Maximum concurrent background device reads per MPS process. Use an integer from `1` to `500`. |

For ordinary failures, the retry delay doubles with each consecutive failure, up to 64 times the refresh interval, with a maximum delay of 24 hours. The 24-hour limit caps the delay between retries; it does not stop retries after 24 hours of failures. A successful refresh resets the failure count. With the default interval, retry delays are 10, 20, 40, 80, 160, and 320 minutes, then 320 minutes for subsequent failures.

In the current implementation, a request timeout suspends background refresh for that connection until the device reconnects. Disconnecting clears the retry state. Disconnected devices are not refreshed, and reconnecting starts a new initial delay.

Existing PostgreSQL deployments must apply the [cache migration](../../Deployment/upgradeVersion.md#upgrade-to-mps-with-the-device-power-state-cache) before starting the upgraded MPS service. The migration is required even when `power_state_cache_enabled` is `false`, because device queries always include the cache columns.

Successful live reads through `GET /api/v1/amt/power/state/:guid` also update the cache. MPS sends the live response first, then attempts the cache write; cache-write exceptions are logged without changing the response. After a standard power action returns AMT success (`ReturnValue = 0`), or an OS power-saving-state change succeeds, MPS sends the action response and then reads and caches the actual device state. An OS action that finds the device already in the requested state does not trigger another read. The requested action itself is never used as the cached state, and the device may still be transitioning when the follow-up read occurs.

With the cache enabled, these route-triggered updates remain active when `power_state_refresh_interval` is `0`; that setting stops only the background refresh. To stop all cache reads and writes, set `power_state_cache_enabled` to `false`. They do not reset the background schedule, retry count, or timeout suspension. The process-wide concurrency setting limits background reads; route-triggered reads share the existing per-device limiter.

The optional OS power-saving-state read falls back to `0` (unknown) on ordinary failure. A timeout on this read suspends the background refresher until reconnect, while the live and post-action paths use `0` and can still cache a successful primary power-state reading. Failed primary reads do not update the cache.

PostgreSQL and MongoDB reject cache writes with a read-start timestamp older than the stored timestamp. Because route-triggered cache writes occur after the HTTP response, an immediate device-list request can still return the previous observation. The Sample UI loads the list before fetching live states, so its displayed state can differ from the earlier list response. Use `powerStateUpdatedAt` to assess freshness; live and cached responses are not guaranteed to match at every instant.

#### Disabling the cache

When `power_state_cache_enabled` is `false`:

- MPS does not refresh power state from CIRA keepalives.
- `GET /api/v1/amt/power/state/:guid` still returns the live reading, but MPS does not write it to the cache.
- MPS does not read the device state after a power action.
- The device API returns `powerState`, `osPowerSavingState`, and `powerStateUpdatedAt` as `null`.

If the cache was enabled earlier, the values it stored remain in the database but are no longer refreshed. MPS returns `null` for them instead of serving a stale reading. The stored values are not deleted.

#### Re-enabling the cache

After `power_state_cache_enabled` is set back to `true` and MPS is restarted, the device API returns the previously stored values again, with their original `powerStateUpdatedAt`. Each value is replaced once its device reconnects and is refreshed, or after a live read or power action for that device. Until then, the timestamp is the only indication that a value predates the period in which the cache was disabled, so consumers should check `powerStateUpdatedAt` before relying on a cached state. A device that stays disconnected keeps its old value and timestamp.
