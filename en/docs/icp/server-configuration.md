---
title: Server Configuration
description: Complete key reference for ICP Server configuration settings in deployment.toml.
slug: /icp/server-configuration
sidebar_position: 15
sidebar_custom_props: { "separatorBefore": "Configurations" }
---

# Server Configuration

All values are set in `<ICP_HOME>/conf/deployment.toml`. Commented-out keys show default values.

## Server settings

| Key                                  | Type      | Default     | Description                                                           |
| ------------------------------------ | --------- | ----------- | --------------------------------------------------------------------- |
| `serverPort`                         | `int`     | `9446`      | HTTPS port for the console and its APIs (GraphQL, auth, observability) |
| `runtimeListenerPort`                | `int`     | `9445`      | HTTPS port that runtimes send heartbeats to                           |
| `authServicePort`                    | `int`     | `9447`      | Port of the built-in user store authentication service               |
| `ldapAuthServicePort`                | `int`     | `9450`      | Port of the LDAP authentication adapter                               |
| `defaultOpensearchAdaptorPort`       | `int`     | `9449`      | Port of the OpenSearch adapter service                                |
| `serverHost`                         | `string`  | `"0.0.0.0"` | Bind address of the console, runtime, and OpenSearch adapter ports    |
| `authServiceHost`                    | `string`  | `"0.0.0.0"` | Bind address of the built-in user store authentication service. See [Restrict access to the internal ports](#restrict-access-to-the-internal-ports) |
| `ldapAuthServiceHost`                | `string`  | `"0.0.0.0"` | Bind address of the LDAP authentication adapter. See [Restrict access to the internal ports](#restrict-access-to-the-internal-ports) |
| `logLevel`                           | `string`  | `"INFO"`    | Has no effect. To change the ICP server log level, set `level` under the `[[ballerina.log.modules]]` entry for `wso2/icp_server` |
| `enableAuditLogging`                 | `boolean` | `true`      | Enable audit log for authentication and management events             |
| `enableMetrics`                      | `boolean` | `true`      | Has no effect in ICP 2.1.0                                            |
| `schedulerIntervalSeconds`           | `int`     | `60`        | How often ICP checks for inactive runtimes and marks them as offline |
| `refreshTokenCleanupIntervalSeconds` | `int`     | `86400`     | How often expired refresh tokens are purged from the database         |

## TLS settings

One keystore serves the certificate for all ICP HTTPS listeners (ports `9445`, `9446`, `9447`, and `9449`). The truststore holds the CAs that ICP trusts when it calls its own auth and OpenSearch adapter services. To use a CA-signed certificate, see [Configure TLS Certificates](configure-tls.md).

| Key                       | Type      | Default                                       | Description |
| ------------------------- | --------- | --------------------------------------------- | ----------- |
| `keystorePath`            | `string`  | `"../conf/security/wso2carbon.jks"`           | JKS or PKCS12 keystore with the server certificate and private key. Keep one private key entry in it |
| `keystorePassword`        | `string`  | `"wso2carbon"`                                | Password of the keystore and its private key |
| `truststorePath`          | `string`  | `"../conf/security/client-truststore.jks"`    | Truststore used to verify the certificates of ICP's internal HTTPS calls |
| `truststorePassword`      | `string`  | `"wso2carbon"`                                | Password of the truststore |
| `observabilityBackendURL` | `string`  | `"https://localhost:9449"`                    | URL ICP uses to call its OpenSearch adapter service. The host name must be in the server certificate |
| `ldapAuthBackendUrl`      | `string`  | `"https://localhost:9450"`                    | URL ICP uses to call its LDAP auth service when the LDAP user store is enabled. The host name must be in the server certificate |

When `authBackendUrl` (see [Authentication settings](#authentication-settings)) points to the built-in user store, it also must use a host name that is in the server certificate. When it points to a custom backend, the host name must match that backend's certificate, and the CA that issued it must be in the truststore. Relative paths are resolved from `<ICP_HOME>/bin`.

## Backend endpoint settings

When ICP is accessed through a different hostname or behind a reverse proxy, set `publicBaseUrl`. ICP derives all the console's backend URLs and the CORS allowed origins from it. The other keys override individual URLs.

| Key                             | Type     | Default                                       | Description                                          |
| ------------------------------- | -------- | --------------------------------------------- | ---------------------------------------------------- |
| `publicBaseUrl`                 | `string` | `"https://localhost:9446"`                    | External base URL of the ICP console (scheme, host, and port, no trailing slash) |
| `backendGraphqlEndpoint`        | `string` | `<publicBaseUrl>/graphql`                     | URL of the ICP GraphQL API endpoint                  |
| `backendAuthBaseUrl`            | `string` | `<publicBaseUrl>/auth`                        | Base URL of the ICP authentication service           |
| `backendObservabilityEndpoint`  | `string` | `<publicBaseUrl>/icp/observability`           | URL of the ICP observability endpoint                |
| `backendWorkflowEndpoint`       | `string` | `<publicBaseUrl>/icp/workflow`                | URL of the ICP workflow management endpoint          |
| `backendTryitEndpoint`          | `string` | `<publicBaseUrl>/icp/tryit`                   | URL of the ICP try-it proxy endpoint                 |
| `backendWsUrl`                  | `string` | `<publicBaseUrl>/runtime-status` (`wss://`)   | WebSocket URL for live runtime status                |

## Authentication settings

| Key                          | Type      | Default                    | Description                                                       |
| ---------------------------- | --------- | -------------------------- | ----------------------------------------------------------------- |
| `authBackendUrl`             | `string`  | `"https://localhost:9447"` | URL of the authentication backend service                         |
| `frontendJwtHMACSecret`      | `string`  | `"default-secret-key-at-least-32-characters-long-for-hs256"` | HMAC-SHA256 secret for signing JWT tokens. The default is public, so change it in production. Use at least 32 characters (not enforced). |
| `userServiceJwtHMACSecret`   | `string`  | `"default-secret-key-at-least-32-characters-long-for-hs256"` | HMAC-SHA256 secret for the tokens ICP uses to call its user store service or a custom authentication backend. Change it in production. Use at least 32 characters. |
| `observabilityJwtHMACSecret` | `string`  | `"default-secret-key-at-least-32-characters-long-for-hs256"` | HMAC-SHA256 secret for the tokens ICP uses to call its OpenSearch adapter. Change it in production. Use at least 32 characters. |
| `defaultTokenExpiryTime`     | `int`     | `3600`                     | JWT access token lifetime in seconds                              |
| `refreshTokenExpiryTime`     | `int`     | `86400`                    | Refresh token lifetime in seconds (default: 1 day)                |
| `enableRefreshTokenRotation` | `boolean` | `true`                     | Rotate refresh token on each use                                  |
| `maxRefreshTokensPerUser`    | `int`     | `10`                       | Not enforced in ICP 2.1.0                                          |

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

If `authBackendUrl` points to a custom backend that validates the token ICP sends, configure the same `userServiceJwtHMACSecret` value there. To avoid storing the secrets in plain text, see [Encrypt Secrets](encrypt-secrets.md).

### Restrict access to the internal ports

The internal ports (`9447`, `9449`, and `9450` by default) only need to be reachable from the ICP server itself. Block incoming connections to them from other machines with a firewall or security group, and don't forward them through a reverse proxy or load balancer. If you changed any of them in `deployment.toml`, restrict your configured ports instead. Outgoing connections from ICP, for example to the MI management API, are not affected.

If `authBackendUrl`, `ldapAuthBackendUrl`, or `observabilityBackendURL` points to a load balancer or another ICP node, also allow connections from your load balancer and ICP nodes.

You can also make the user store services listen only on the local machine. Add these keys before the first `[section]` header, and restart ICP:

```toml
authServiceHost = "localhost"
ldapAuthServiceHost = "localhost"
```

Use this only if `authBackendUrl` and `ldapAuthBackendUrl` use `localhost`, which is the default. If they use another host name, for example because of your [TLS certificate](configure-tls.md), use a firewall instead, or ICP may not be able to reach these services and sign-in fails.

The OpenSearch adapter port (`9449` by default) uses `serverHost`, which also applies to the console and runtime ports, so restrict it with a firewall.

## MI management access settings

| Key               | Type      | Default | Description |
| ----------------- | --------- | ------- | ----------- |
| `miTunnelEnabled` | `boolean` | `false` | Send management requests to MI runtimes in heartbeat responses instead of calling each runtime's management API directly. Use this when ICP cannot reach the MI management API, for example when MI runs behind a load balancer. Requires WSO2 Integrator: MI 4.7.0 or later. |

Add `miTunnelEnabled` before the first `[section]` header and restart ICP. For details, see [Connect MI behind a load balancer](https://mi.docs.wso2.com/en/4.7.0/install-and-setup/install/connecting-an-integration-to-icp/#connect-mi-behind-a-load-balancer) in the MI documentation.

## Runtime management TLS settings

ICP calls each runtime's management API directly, over HTTPS, to show artifact source and WSDLs, change loggers, enable or disable artifacts, and toggle tracing and statistics. These settings control how ICP verifies the certificate the runtime presents. They don't apply to MI runtimes when `miTunnelEnabled` is `true`, because ICP then doesn't call the MI management API directly.

:::info
`artifactsApiTrustStorePath` and `artifactsApiTrustStorePassword` are available from ICP 2.1.0. For earlier versions, see [Trust an internal CA on ICP 2.0.0](#trust-an-internal-ca-on-icp-200).
:::

| Key                              | Section                | Type      | Default | Description                                                                                                  |
| -------------------------------- | ---------------------- | --------- | ------- | ------------------------------------------------------------------------------------------------------------ |
| `artifactsApiAllowInsecureTLS`   | top level              | `boolean` | `true`  | Skip certificate validation for the console's management calls (artifact source, WSDL, loggers, MI users)  |
| `artifactsApiAllowInsecureTLS`   | `[icp_server.storage]` | `boolean` | `true`  | Skip certificate validation for artifact control commands (enable, disable, statistics) and tracing changes |
| `artifactsApiTrustStorePath`     | `[icp_server.storage]` | `string`  | `""`    | JKS or PKCS12 truststore used to validate runtime certificates. Empty uses the JVM's default `cacerts`      |
| `artifactsApiTrustStorePassword` | `[icp_server.storage]` | `string`  | `""`    | Password of the truststore. Can be encrypted with the cipher tool (see [Encrypt Secrets](encrypt-secrets.md)) |

`artifactsApiAllowInsecureTLS` appears in two places, and each controls a different set of calls. Set both to `false` in production.

### Trust a runtime certificate issued by an internal CA

When a runtime, or a gateway in front of it, presents a certificate issued by a private or internal CA:

1. Create a truststore that contains the CA certificate:

    ```bash
    keytool -importcert -alias internal-ca -file internal-ca.crt \
      -storetype PKCS12 -keystore ../conf/security/mi-truststore.p12 \
      -storepass <truststore-password>
    ```

2. Configure it in `<ICP_HOME>/conf/deployment.toml`. Add the top-level key before any `[icp_server.*]` table:

    ```toml
    artifactsApiAllowInsecureTLS = false

    [icp_server.storage]
    artifactsApiAllowInsecureTLS = false
    artifactsApiTrustStorePath = "../conf/security/mi-truststore.p12"
    artifactsApiTrustStorePassword = "<truststore-password>"
    ```

    If you use a relative path, it is resolved from `<ICP_HOME>/bin`, because ICP is started from the `bin` directory.

3. Restart ICP.

The truststore replaces the JVM's default `cacerts` for these calls. If some runtimes use publicly signed certificates, import those CAs into the truststore as well. The certificate's host name must match the runtime's management hostname.

ICP fails to start if the truststore cannot be loaded, for example if the file is missing, the password is wrong, or the file is not a JKS or PKCS12 store. ICP logs a warning at startup if a truststore is set while either `artifactsApiAllowInsecureTLS` key is still `true`, because the truststore is not used while validation is off.

### Trust an internal CA on ICP 2.0.0

ICP 2.0.0 has no truststore setting for these calls. To keep validation on, import the CA into the `cacerts` of the JRE that runs ICP, set both `artifactsApiAllowInsecureTLS` keys to `false`, and restart ICP:

```bash
keytool -importcert -alias internal-ca -file internal-ca.crt -cacerts -storepass changeit
```

This change applies to the whole JVM and is lost when the JRE is upgraded.
