Reference for multi-tenancy in the Cloud-v3 deployment with Console, Kong and Keycloak. For the steps to turn it on and try it, see the [Multi-Tenancy with Keycloak and Kong tutorial](../../Tutorials/multitenancyKeycloak.md).

## Overview

A tenant is a customer whose users, domains, profiles, CIRA configs and devices are kept apart from other tenants on the same deployment. Console scopes its data by a tenant ID that it reads from the `x-tenant-id` request header. In a multi-tenant deployment, the gateway sets that header from a verified token, so the client never supplies it.

| Part | Role |
|---|---|
| Keycloak | Stores each user's tenant as the `tenant_id` attribute and adds it to the access token as a claim. |
| Kong | Verifies the token, removes any `x-tenant-id` header sent by the client, and sets `x-tenant-id` from the claim. Rejects a token without a valid claim. |
| Console | Resolves the tenant from `x-tenant-id` and scopes every request to it. It needs no tenant setting of its own. |
| RPC-Go | Uses the user's token. It needs no tenant setting. |

!!! important "Important - Console Trusts the Header"
    Console does not verify who set `x-tenant-id`. Anything that can reach Console without going through Kong can choose any tenant. Keep Console reachable only through Kong. The Cloud-v3 deployment does not publish Console's ports to the host.

## Request Flow

1. The client sends an API request with the access token (`Authorization: Bearer ...`) and possibly an `x-tenant-id` header.
2. Kong's `jwt` plugin verifies the token signature and expiry against Keycloak's key.
3. Kong removes the client's `x-tenant-id` header.
4. Kong reads the tenant claim from the verified token. If it is missing or invalid, Kong answers `403` and the request does not reach Console.
5. Kong sets `x-tenant-id` to the claim value and forwards the request to Console.
6. Console scopes the request to that tenant.

The login, health and version routes only have the header removed, because they carry no verified token.

## Tenant ID Format

A tenant ID is valid when it matches:

```text
^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$
```

That is letters, digits, `_` and `-`, up to 64 characters, starting with a letter or digit. Console applies the same rule to the header, and Keycloak validates the attribute with it.

## Deployment Settings

Set these in the `.env` file of the Cloud-v3 deployment repository. The realm and Kong files are generated from them, so apply a change as described in the tutorial.

| Setting | Default | Description |
|---|---|---|
| `TENANCY_ENABLED` | `false` | `true` turns on the Kong tenant logic. With `false`, Kong leaves the `x-tenant-id` header alone, as in a single-tenant deployment. |
| `TENANT_CLAIM` | `tenantid` | Name of the access token claim that carries the tenant. Letters, digits, `_` and `-`. It must match the Keycloak mapper, and the deployment sets both from this one value. |
| `TENANCY_DEMO_USERS` | `false` | `true` adds the users `tenant-a-user` (tenant `tenant-a`) and `tenant-b-user` (tenant `tenant-b`), with the `CONSOLE_USER_PASSWORD` password. |
| `CONSOLE_USER_TENANT` | empty | Tenant for the main app user (`CONSOLE_USER_NAME`). Set it so that user keeps working while `TENANCY_ENABLED=true`. |

## Keycloak Configuration

The generated `console` realm contains:

| Element | Detail |
|---|---|
| Client mapper `tenant-claim` | On the `device-management-toolkit` client. Type: User Attribute. Copies the user attribute `tenant_id` into the **access token** under the claim named by `TENANT_CLAIM`, as a string. |
| User profile attribute `tenant_id` | Declared in the realm's user profile, because Keycloak drops attributes that are not declared. Only an administrator can view or edit it. A pattern validation enforces the tenant ID format. |
| Users | Each user's `tenant_id` attribute is its tenant. Users without it have no tenant claim. |

Other identity providers work the same way if their access tokens are signed JWTs that carry the tenant in a top-level string claim. Kong must then be configured to verify those tokens, and the claim name set in `TENANT_CLAIM`. This guide covers Keycloak only.

## Kong Configuration

With `TENANCY_ENABLED=true`, the generated Kong configuration adds a `post-function` plugin to the Console routes.

| Routes | Behavior |
|---|---|
| API (`/api`) and relay (`/relay/webrelay.ashx`) | After the `jwt` plugin verifies the token: remove the client's `x-tenant-id`, read the claim, reject with `403` if missing or invalid, otherwise set `x-tenant-id`. |
| Login (`/api/v1/authorize`), health, version | Remove the client's `x-tenant-id`. |

The plugin decodes the token payload with the `cjson` library. Kong's Lua sandbox blocks it by default, so the deployment sets `KONG_UNTRUSTED_LUA_SANDBOX_REQUIRES=cjson.safe` for the Kong service. The CIRA connection from devices uses a TCP route with no HTTP headers, so it carries no tenant. A device's tenant comes from its Console record.

## What Is Scoped to a Tenant

Console scopes these by tenant ID:

- Domains (provisioning certificates), AMT profiles, CIRA configs, wireless and IEEE 802.1x configs
- Devices
- The Vault path for a domain's certificate password, `certs/domains/<tenant>/<name>`

The same name can exist in more than one tenant.

## Behavior

| Situation | Result |
|---|---|
| Valid token with a tenant claim | The request runs as that tenant. |
| Client sends `x-tenant-id` with a valid token | Kong replaces it with the claim value. |
| Token without a tenant claim, or an invalid claim value | `403` `{"message":"tenant claim missing or invalid"}`. |
| No token, or an invalid token | `401`. |
| Data created before tenant mode | It has an empty tenant. Tenant users cannot see it. |
| `TENANCY_ENABLED=false` | Kong does not change the header. Behavior is as in a single-tenant deployment. |

## Limitations

- Tenant mode applies to Console with Keycloak sign-in. In basic-auth mode there is no token to read a tenant from.
- RPS is not tenant-aware in this setup. RPS takes its tenant from the message RPC-Go sends, which Kong cannot verify, so deployments that run RPS are outside this guide.
- Per-tenant encryption keys and per-tenant MPS certificates are not provided. The tenants share the deployment's encryption key and MPS certificates.
- Authorization is by tenant only. Any valid user of a tenant has full access to that tenant's data in Console.

## Comparison with MPS and RPS v2

MPS and RPS v2 read the tenant from a claim of the token as well, selected by the `jwt_tenant_property` setting, through the custom middleware described in [Middleware Extensibility](../middlewareExtensibility.md). In the Cloud-v3 setup the gateway does this once, and Console reads only the header.

## Troubleshooting

| Symptom | Check |
|---|---|
| `403` for every request | The user has no `tenant_id`, or `TENANT_CLAIM` differs from the claim in the token. Decode the token and look for the claim. |
| The claim is missing in a fresh token | The realm was not regenerated after the settings changed. |
| Kong logs `require 'cjson.safe' not allowed within sandbox` and returns `500` | `KONG_UNTRUSTED_LUA_SANDBOX_REQUIRES=cjson.safe` is not set on the Kong service. |
| A tenant user cannot see older data | The older data has an empty tenant. |
