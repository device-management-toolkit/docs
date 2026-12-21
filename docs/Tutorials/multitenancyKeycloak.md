Host several tenants on one Cloud-v3 deployment, so each customer's users see and manage only their own domains, profiles, CIRA configs and devices. The tenant is declared in Keycloak and carried in the signed access token. Kong reads it from the token and passes it to Console, so a client cannot choose its own tenant.

This tutorial turns on tenant mode, adds users for two tenants, and shows the isolation working. For how it works and every setting, see the [Multi-Tenancy reference](../Reference/Console/multitenancy.md).

!!! note "Note - Scope"
    This tutorial covers the Cloud-v3 deployment with Console and RPC-Go (no RPS), with Keycloak sign-in. Tenant support for deployments that also run RPS is not part of it yet.

## Prerequisites

- The Cloud-v3 deployment repository, started with `make up-keycloak`, with the Console, Kong and Keycloak services healthy. Console must be reachable only through Kong. The deployment does not publish Console's ports.
- Access to the `.env` file in the deployment folder.
- `curl` and `jq` on the machine where you run the checks.

## How It Works

```mermaid
sequenceDiagram
    participant C as Client (UI, RPC-Go, curl)
    participant K as Kong
    participant I as Keycloak
    participant S as Console
    C->>I: Sign in (the user has a tenant_id attribute)
    I-->>C: Access token with the tenant claim
    C->>K: API request with the token and any x-tenant-id header
    K->>K: Verify the token, remove the client's x-tenant-id
    K->>S: Request with x-tenant-id set from the token claim
    S-->>C: Only that tenant's data
```

- Each Keycloak user has a `tenant_id` attribute. A mapper copies it into the access token as a claim.
- Kong verifies the token, removes any `x-tenant-id` header the client sent, and sets `x-tenant-id` from the claim.
- A token without a valid tenant claim is rejected with `403`.
- Console keeps resolving the tenant from `x-tenant-id`, as before.

## Turn On Tenant Mode

1. Open the `.env` file in the deployment folder and set:

    ```text
    TENANCY_ENABLED=true
    TENANT_CLAIM=tenantid
    TENANCY_DEMO_USERS=true
    ```

    `TENANCY_DEMO_USERS` adds two users, `tenant-a-user` and `tenant-b-user`, with the `CONSOLE_USER_PASSWORD` password. Leave it `false` when you create your own users.

2. Give the main app user a tenant, so it keeps working. While tenant mode is on, Kong rejects a user without a tenant.

    ```text
    CONSOLE_USER_TENANT=tenant-main
    ```

3. Apply the change. The Keycloak realm and the Kong configuration are generated once, so remove the generated files, start the deployment, and recreate Keycloak and Kong:

    ```bash
    docker run --rm -v "$PWD/generated:/g" alpine sh -c 'rm -rf /g/keycloak /g/kong'
    make up-keycloak
    docker compose -f docker-compose.yml -f docker-compose.keycloak.yml up -d --force-recreate keycloak kong
    ```

    This keeps the Console database and the Vault data.

!!! important "Important - Existing Data"
    Data created before tenant mode has an empty tenant. Tenant users cannot see it.

## Declare a Tenant for a User

The generated realm already does the Keycloak side. It contains a mapper named `tenant-claim` on the `device-management-toolkit` client, and it declares `tenant_id` in the realm's user profile so Keycloak keeps the attribute. Only an administrator can set it.

To add a tenant, create a user in the `console` realm and give it the attribute:

1. Open the Keycloak admin console at `https://<host>:8443` and sign in to the `master` realm as `admin`.
2. Switch to the `console` realm and open **Users** > **Add user**.
3. Enter a username, email, first name and last name, and create the user.
4. On the user's **Details** tab, set **Tenant ID** to the tenant, for example `tenant-c`. Use letters, digits, `_` and `-`, up to 64 characters, starting with a letter or digit.
5. On the **Credentials** tab, set a permanent password.

Users with the same **Tenant ID** share the tenant's data.

## Try It

These steps use the demo users and the password grant. The password grant is off by default. Turn it on only for testing, as described in the deployment Readme (`KEYCLOAK_DIRECT_ACCESS_GRANTS`).

1. Get a token for each tenant and check the claim:

    ```bash
    HOST=<host>
    token() {
      curl -sk -d grant_type=password -d client_id=device-management-toolkit \
        -d username="$1" --data-urlencode "password=$CONSOLE_USER_PASSWORD" \
        "https://$HOST:8443/realms/console/protocol/openid-connect/token" | jq -r .access_token
    }
    A=$(token tenant-a-user); B=$(token tenant-b-user)
    echo "$A" | cut -d. -f2 | base64 -d 2>/dev/null | jq '{preferred_username, tenantid, aud}'
    ```

    The output shows `tenantid` set to `tenant-a`.

2. Create a CIRA config as tenant A, then list as each tenant:

    ```bash
    curl -sk -X POST "https://$HOST/api/v1/admin/ciraconfigs" \
      -H "Authorization: Bearer $A" -H 'Content-Type: application/json' \
      -d '{"configName":"demo","mpsServerAddress":"'$HOST'","mpsPort":4433,"username":"admin","password":"Passw0rd!2345","commonName":"'$HOST'","serverAddressFormat":3,"authMethod":2,"mpsRootCertificate":"x","proxyDetails":""}'
    curl -sk -H "Authorization: Bearer $A" "https://$HOST/api/v1/admin/ciraconfigs" | jq '[.[].configName]'
    curl -sk -H "Authorization: Bearer $B" "https://$HOST/api/v1/admin/ciraconfigs" | jq '[.[].configName]'
    ```

    Tenant A sees `["demo"]`. Tenant B sees `[]`. Requesting `demo` by name as tenant B returns `404`. Tenant B can create its own `demo` without a conflict.

3. Try to switch tenant with a header:

    ```bash
    curl -sk -H "Authorization: Bearer $A" -H 'x-tenant-id: tenant-b' "https://$HOST/api/v1/admin/ciraconfigs" | jq '[.[].configName]'
    ```

    The result is still tenant A's data. Kong replaced the header.

4. Check a request without a tenant claim. A user with no `tenant_id` gets:

    ```text
    HTTP 403  {"message":"tenant claim missing or invalid"}
    ```

    A request without a token gets `401`.

## Provision a Device for a Tenant

Run RPC-Go with the tenant user's token. RPC-Go needs no tenant setting: Kong sets the tenant from the token, and a tenant value from RPC-Go has no effect. Obtain the token as in the previous section and pass it in the `AUTH_TOKEN` environment variable. The profile and domain you export must exist in that tenant.

```bash
AUTH_TOKEN="$A" sudo --preserve-env=AUTH_TOKEN ./rpc activate \
  --url "https://$HOST/api/v1/admin/profiles/export/<profile>?domainName=<domain>" \
  -n --skip-amt-cert-check
```

The device is registered in Console under the token's tenant.

## Turn Tenant Mode Off

Set `TENANCY_ENABLED=false` and apply the change as in [Turn On Tenant Mode](#turn-on-tenant-mode). Kong then leaves the `x-tenant-id` header alone, as in a single-tenant deployment.

## Troubleshooting

| Symptom | Check |
|---|---|
| `403 tenant claim missing or invalid` for every user | The user has no **Tenant ID**, or `TENANT_CLAIM` does not match the mapper's claim name. Decode the token and look for the claim. |
| A user sees no data they created before | Tenant mode is on and the data has an empty tenant. |
| The claim is missing for a user that has a **Tenant ID** | Regenerate the realm after changing the settings (see [Turn On Tenant Mode](#turn-on-tenant-mode)). Sign out and in again to get a new token. |
| Changed settings have no effect | The realm and Kong files are generated once. Remove them as shown and recreate the services. |
| `Account is not fully set up` on the token request | The user needs an email, first name and last name. Demo users have them. For other users, complete the profile. |
