---
title: Server Configuration
description: Complete key reference for ICP Server configuration settings in deployment.toml.
---

# Server Configuration

All values are set in `<ICP_HOME>/conf/deployment.toml`. Commented-out keys show default values.

## Server settings

| Key                                  | Type      | Default     | Description                                                           |
| ------------------------------------ | --------- | ----------- | --------------------------------------------------------------------- |
| `serverPort`                         | `int`     | `9446`      | HTTPS port for all ICP endpoints                                      |
| `serverHost`                         | `string`  | `"0.0.0.0"` | Bind address of the console, runtime, and OpenSearch adapter ports    |
| `authServiceHost`                    | `string`  | `"0.0.0.0"` | Bind address of the built-in user store authentication service (default port `9447`). See [Restrict access to the internal ports](#restrict-access-to-the-internal-ports) |
| `ldapAuthServiceHost`                | `string`  | `"0.0.0.0"` | Bind address of the LDAP authentication adapter (default port `9450`). See [Restrict access to the internal ports](#restrict-access-to-the-internal-ports) |
| `logLevel`                           | `string`  | `"INFO"`    | Log verbosity — `DEBUG`, `INFO`, `WARN`, `ERROR`                      |
| `enableAuditLogging`                 | `boolean` | `true`      | Enable audit log for authentication and management events             |
| `enableMetrics`                      | `boolean` | `true`      | Expose Prometheus metrics endpoint                                    |
| `schedulerIntervalSeconds`           | `int`     | `60`        | How often ICP checks for inactive runtimes and marks them as offline |
| `refreshTokenCleanupIntervalSeconds` | `int`     | `86400`     | How often expired refresh tokens are purged from the database         |

## Backend endpoint settings

These values default to `localhost:9446` and must be updated when ICP is accessed through a different hostname or behind a reverse proxy.

| Key                             | Type     | Default                                       | Description                                          |
| ------------------------------- | -------- | --------------------------------------------- | ---------------------------------------------------- |
| `backendGraphqlEndpoint`        | `string` | `"https://localhost:9446/graphql"`            | URL of the ICP GraphQL API endpoint                  |
| `backendAuthBaseUrl`            | `string` | `"https://localhost:9446/auth"`               | Base URL of the ICP authentication service           |
| `backendObservabilityEndpoint`  | `string` | `"https://localhost:9446/icp/observability"`  | URL of the ICP observability endpoint                |

## Authentication settings

| Key                          | Type      | Default                    | Description                                                       |
| ---------------------------- | --------- | -------------------------- | ----------------------------------------------------------------- |
| `authBackendUrl`             | `string`  | `"https://localhost:9447"` | URL of the authentication backend service                         |
| `frontendJwtHMACSecret`      | `string`  | —                          | HMAC-SHA256 secret for signing JWT tokens (minimum 32 characters) |
| `userServiceJwtHMACSecret`   | `string`  | —                          | HMAC-SHA256 secret for the tokens ICP uses to call its user store service or a custom authentication backend. Change it in production. Use at least 32 characters. |
| `observabilityJwtHMACSecret` | `string`  | —                          | HMAC-SHA256 secret for the tokens ICP uses to call its OpenSearch adapter. Change it in production. Use at least 32 characters. |
| `defaultTokenExpiryTime`     | `int`     | `3600`                     | JWT access token lifetime in seconds                              |
| `refreshTokenExpiryTime`     | `int`     | `86400`                    | Refresh token lifetime in seconds (default: 1 day)                |
| `enableRefreshTokenRotation` | `boolean` | `true`                     | Rotate refresh token on each use                                  |
| `maxRefreshTokensPerUser`    | `int`     | `10`                       | Maximum active refresh tokens per user (`0` = unlimited)          |

## Secure the internal services

ICP runs its user store and OpenSearch adapter as internal services, by default on ports `9447`, `9449`, and `9450`. Only the ICP server calls them. Browsers and integration runtimes use ports `9446` and `9445` by default.

Before going to production, set your own secrets and close the internal ports to other machines.

### Set your own JWT secrets

ICP signs its tokens with three secrets. Replace the default value of all three, and generate a different value for each one:

```bash
openssl rand -base64 32
```

`userServiceJwtHMACSecret` and `observabilityJwtHMACSecret` are not in the default `deployment.toml`, so add them. Place all three keys before the first `[section]` header:

```toml
frontendJwtHMACSecret = "<secret-1>"
userServiceJwtHMACSecret = "<secret-2>"
observabilityJwtHMACSecret = "<secret-3>"
```

Restart ICP. Changing `frontendJwtHMACSecret` signs out all console users.

If `authBackendUrl` points to a custom backend that validates the token ICP sends, configure the same `userServiceJwtHMACSecret` value there. To avoid storing the secrets in plain text, see [Encrypt Secrets](../../manage/icp/encrypt-secrets.md).

### Restrict access to the internal ports

The internal ports (`9447`, `9449`, and `9450` by default) only need to be reachable from the ICP server itself. Block incoming connections to them from other machines with a firewall or security group, and don't forward them through a reverse proxy or load balancer. If you changed any of them in `deployment.toml`, restrict your configured ports instead. Outgoing connections from ICP, for example to the MI management API, are not affected.

If `authBackendUrl`, `ldapAuthBackendUrl`, or `observabilityBackendURL` points to a load balancer or another ICP node, also allow connections from your load balancer and ICP nodes.

You can also make the user store services listen only on the local machine. Add these keys before the first `[section]` header, and restart ICP:

```toml
authServiceHost = "localhost"
ldapAuthServiceHost = "localhost"
```

Use this only if `authBackendUrl` and `ldapAuthBackendUrl` use `localhost`, which is the default. If they use another host name, for example because of your TLS certificate, use a firewall instead, or ICP may not be able to reach these services and sign-in fails.

The OpenSearch adapter port (`9449` by default) uses `serverHost`, which also applies to the console and runtime ports, so restrict it with a firewall.
