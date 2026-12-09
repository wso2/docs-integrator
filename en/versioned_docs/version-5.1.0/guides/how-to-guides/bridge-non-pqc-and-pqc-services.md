---
sidebar_position: 10
title: "Bridge Post-quantum cryptography (PQC) and Non-PQC with WSO2 Integrator"
description: Use WSO2 Integrator to connect services that only support classical TLS with services that require post-quantum (PQC) TLS, using four bridge patterns and a local test setup.
slug: /guides/how-to-guides/bridge-non-pqc-and-pqc-services
card_icon: security
card_summary: Connect classical TLS and post-quantum TLS services through WSO2 Integrator.
card_keywords: [pqc, post-quantum, tls, x25519mlkem768, ml-kem, hybrid key exchange, legacy, openssl, harvest now decrypt later]
---

# Bridge Post-quantum cryptography (PQC) and Non-PQC with WSO2 Integrator

**Time:** 30 minutes | **What you'll build:** Four patterns of bridging between classical and post-quantum services, and testing them locally with OpenSSL.

## Introduction

Large-scale quantum computers are expected to break the public-key algorithms that most systems use today, such as RSA and elliptic-curve cryptography. An attacker can record encrypted traffic now and decrypt it later or forge signatures when such a cryptographically relevant quantum computer is available. This is known as a harvest-now, decrypt-later or trust now, forge later attack.

Only a few organizations can upgrade every client and server at once to use post-quantum cryptography (PQC). A bridge lets the PQC-ready parts of a system use post-quantum protection now while legacy parts catch up. By deploying WSO2 Integrator closely with a non-PQC component, such as in proxy mode or as a sidecar, you effectively transform that non-PQC actor into a PQC-compliant actor.

WSO2 Integrator 5.1 can sit between services that only speak classical TLS and services that require PQC TLS. It terminates TLS on one side and opens a new TLS connection on the other. Each leg negotiates the strongest key exchange both of its ends support. Keep the classical leg inside a trusted network.

This guide covers four bridge patterns:

- **Pattern 1, legacy client to PQC server:** Client → non-PQC TLS → Integrator → PQC TLS → Server
- **Pattern 2, PQC client to legacy server:** Client → PQC TLS → Integrator → non-PQC TLS → Server
- **Pattern 3:** An orchestration of PQC services and legacy services, exposed over PQC TLS
- **Pattern 4:** An orchestration of PQC services and legacy services, exposed over non-PQC TLS

## How PQC TLS works in WSO2 Integrator

HTTP listeners and clients in WSO2 Integrator 5.1 offer the hybrid key exchange group `X25519MLKEM768` for TLS 1.3 by default. This group combines ML-KEM-768 (NIST FIPS 203) with classical X25519, so a connection stays secure as long as either algorithm remains unbroken.

Both listeners and clients use this default order of preference:

| Preference | Group | Type |
|---|---|---|
| 1 | `X25519MLKEM768` | Hybrid post-quantum |
| 2 | `x25519` | Classical |
| 3 | `secp256r1` | Classical |
| 4 | `secp384r1` | Classical |
| 5 | `secp521r1` | Classical |

Three rules explain the bridge patterns:

- **The server picks the group.** The client offers its list, and the server selects one. A generic server may choose a classical group even when the client supports the hybrid one, based on its own preference. By default, the WSO2 Integrator listener always chooses the hybrid group if the client supports it.
- **Fallback is automatic.** Each side also offers classical groups, so a connection to a non-PQC peer still succeeds over classical TLS.
- **Protection applies per connection.** A connection is post-quantum protected only if it actually negotiates `X25519MLKEM768`. Both ends of that TLS connection must support it, including any load balancer, API gateway, or proxy that terminates TLS. Current Chrome, Firefox, and Edge, and OpenSSL 3.5 or later, support it.

## Pattern 1: Legacy client to PQC server

Client → non-PQC TLS → Integrator → PQC TLS → Server

![Pattern 1 overview: a legacy client calls the integrator over classical TLS, and the integrator calls the PQC server over PQC TLS](/img/guides/how-to-guides/pqc-bridge/pattern-1-overview.png)

Use this pattern when existing clients can't be modified, but a backend or partner API now requires post-quantum TLS. Examples include an older application, a device, or a third-party system. The integrator gives the legacy client a classical TLS endpoint and makes the outbound call over hybrid PQC TLS.

![Pattern 1 sequence of the TLS handshakes on each leg](/img/guides/how-to-guides/pqc-bridge/pattern-1-sequence.png)

The integrator completes a classical handshake with the legacy client, then opens a separate hybrid PQC connection to the server before forwarding the request.

### How each leg negotiates

| Leg | TLS role of the integrator | What is offered | Negotiated group |
|---|---|---|---|
| Client → Integrator | Server (HTTP listener) | Legacy client offers classical groups only | Classical, such as `x25519` or `secp256r1` |
| Integrator → Server | Client (HTTP client) | Integrator offers `X25519MLKEM768` first | `X25519MLKEM768` |

The integrator listener supports the hybrid group, but the legacy client doesn't offer it, so that leg falls back to classical TLS. The outbound leg is post-quantum protected when the PQC server selects `X25519MLKEM768`.

### Sample integration

```ballerina
import ballerina/http;

// Legacy-facing side: HTTPS listener for non-PQC clients
listener http:Listener legacyListener = new (9443, {
    secureSocket: {
        key: {
            certFile: "<cert_file>",
            keyFile: "<key_file>"
        }
    }
});

// PQC-facing side: HTTPS client that offers X25519MLKEM768 by default
final http:Client pqcBackendClient = check new ("https://pqc-server.example.com:8443", {
    secureSocket: {
        cert: "<server_cert_file>"
    }
});

// Pass every request through to the PQC server unchanged
service / on legacyListener {
    resource function 'default [string... path](http:Request req)
            returns http:Response|error {
        return pqcBackendClient->forward(req.rawPath, req);
    }
}
```

### Points to note

- **Enforce PQC-only on the PQC server, not the integrator.** If the server accepts only `X25519MLKEM768`, a misconfigured bridge fails loudly instead of quietly falling back to classical.
- **The inbound leg is still harvestable.** Run the integrator as close to the legacy clients as possible, such as in the same network zone, so classical traffic doesn't cross untrusted networks.

## Pattern 2: PQC client to legacy server

Client → PQC TLS → Integrator → non-PQC TLS → Server

![Pattern 2 overview: a PQC client calls the integrator over PQC TLS, and the integrator calls the legacy server over classical TLS](/img/guides/how-to-guides/pqc-bridge/pattern-2-overview.png)

Use this pattern to give clients a post-quantum-protected endpoint while the backend can't be modified yet. The clients might be browsers, partner systems, or PQC-enabled applications. The backend might be a legacy service, a mainframe adapter, or a vendor product on an older TLS stack. The integrator terminates hybrid PQC TLS at the edge and calls the backend over classical TLS.

![Pattern 2 sequence of the TLS handshakes on each leg](/img/guides/how-to-guides/pqc-bridge/pattern-2-sequence.png)

The integrator listener selects the hybrid group for the PQC client. The legacy server ignores the hybrid offer in step 4 and selects a classical group, so the connection still succeeds.

### How each leg negotiates

| Leg | TLS role of the integrator | What is offered | Negotiated group |
|---|---|---|---|
| Client → Integrator | Server (HTTP listener) | PQC client offers `X25519MLKEM768` | `X25519MLKEM768`, selected by the integrator listener |
| Integrator → Server | Client (HTTP client) | Integrator offers `X25519MLKEM768` first, then classical groups | Classical, because the legacy server doesn't support the hybrid group |

On the inbound leg, the integrator is the TLS server, so it chooses the group. Its default preference puts `X25519MLKEM768` first. On the outbound leg, the legacy server ignores the hybrid group and selects a classical one, so the connection still succeeds.

### Sample integration

```ballerina
import ballerina/http;

// PQC-facing side: HTTPS listener that offers X25519MLKEM768 by default
listener http:Listener pqcListener = new (9443, {
    secureSocket: {
        key: {certFile: "<cert_file>", keyFile: "<key_file>"},
        protocol: {
            name: http:TLS,
            versions: ["TLSv1.3"]
        }
    }
});

// Legacy-facing side: HTTPS client to a non-PQC server
final http:Client legacyBackendClient = check new ("https://legacy.internal.example.com:8243", {
    secureSocket: {
        cert: "<server_cert_file>"
    }
});

// Pass every request through to the legacy server unchanged
service / on pqcListener {
    resource function 'default [string... path](http:Request req)
            returns http:Response|error {
        return legacyBackendClient->forward(req.rawPath, req);
    }
}
```

### Points to note

- **The integrator must be the first TLS endpoint.** If a load balancer, API gateway, or proxy terminates TLS in front of the integrator, that component also needs `X25519MLKEM768` support. Otherwise, the internet-facing leg falls back to classical TLS.
- **Restrict the listener to TLS 1.3.** The protocol version configuration on the listener guarantees PQC-capable clients can't be pushed down to TLS 1.2.
- **Keep the legacy leg short and private.** Put the integrator and the legacy server in the same trusted network segment, and consider mutual TLS on that hop. This leg remains exposed to harvest-now-decrypt-later attacks until the server is changed to PQC.

## Pattern 3: Orchestration of PQC services and legacy services, exposed over PQC TLS

Client → PQC TLS → Integrator → PQC TLS → PQC backend, and → non-PQC TLS → legacy backend

Use this pattern when PQC-capable clients need one protected endpoint in front of a mix of PQC and legacy backends.

An orchestrated service calls more than one backend and combines the results into one response. Here, one backend is PQC-enabled, and the other is a legacy non-PQC service. The integrator holds three separate TLS connections, and each one negotiates its own key exchange.

![Pattern 3 overview: a PQC client calls the integrator over PQC TLS, and the integrator calls a PQC backend over PQC TLS and a legacy backend over classical TLS](/img/guides/how-to-guides/pqc-bridge/pattern-3-overview.png)

The client leg and the PQC backend leg are post-quantum protected. Data from the legacy backend still crosses one classical leg.

| Leg | TLS role of the integrator | Negotiated group |
|---|---|---|
| Client → Integrator | Server (HTTP listener) | `X25519MLKEM768`, selected by the integrator listener |
| Integrator → PQC backend | Client (HTTP client) | `X25519MLKEM768` |
| Integrator → Legacy backend | Client (HTTP client) | Classical, because the backend doesn't support the hybrid group |

### Sample integration

This example returns an order summary that combines customer data from the legacy backend with payment data from the PQC backend.

```ballerina
import ballerina/http;

// Client-facing side: offers X25519MLKEM768 by default
listener http:Listener orchestrationListener = new (9443, {
    secureSocket: {
        key: {certFile: "<cert_file>", keyFile: "<key_file>"},
        protocol: {name: http:TLS, versions: ["TLSv1.3"]}
    }
});

// PQC backend: negotiates X25519MLKEM768
final http:Client paymentService = check new ("https://payments.example.com:8443", {
    secureSocket: {
        cert: "<payment_service_cert_file>"
    }
});

// Legacy backend: falls back to a classical group
final http:Client customerService = check new ("https://customers.internal.example.com:8243", {
    secureSocket: {
        cert: "<customer_service_cert_file>"
    }
});

service /orders on orchestrationListener {
    resource function get [string customerId]/summary() returns json|error {
        json customer = check customerService->get("/customers/" + customerId);
        json payments = check paymentService->get("/payments?customer=" + customerId);
        return {customer, payments};
    }
}
```

## Pattern 4: Orchestration of PQC services and legacy services, exposed over non-PQC TLS

Client → non-PQC TLS → Integrator → PQC TLS → PQC backend, and → non-PQC TLS → legacy backend

Use this pattern when existing clients can't be modified, but one of the backends they depend on now requires PQC TLS.

An orchestrated service calls more than one backend and combines the results into one response. Here, one backend is PQC-enabled, and the other is a legacy non-PQC service. The integrator holds three separate TLS connections, and each one negotiates its own key exchange.

![Pattern 4 overview: a legacy client calls the integrator over classical TLS, and the integrator calls a PQC backend over PQC TLS and a legacy backend over classical TLS](/img/guides/how-to-guides/pqc-bridge/pattern-4-overview.png)

Only the PQC backend leg is post-quantum protected. Data from the PQC backend is returned to the client over classical TLS.

| Leg | TLS role of the integrator | Negotiated group |
|---|---|---|
| Client → Integrator | Server (HTTP listener) | Classical, because the legacy client doesn't offer the hybrid group |
| Integrator → PQC backend | Client (HTTP client) | `X25519MLKEM768` |
| Integrator → Legacy backend | Client (HTTP client) | Classical, because the backend doesn't support the hybrid group |

### Sample integration

This example returns an order summary that combines customer data from the legacy backend with payment data from the PQC backend.

```ballerina
import ballerina/http;

// Client-facing side: legacy clients offer only classical groups,
// so this leg negotiates a classical group
listener http:Listener orchestrationListener = new (9443, {
    secureSocket: {
        key: {
            certFile: "<cert_file>",
            keyFile: "<key_file>"
        }
    }
});

// PQC backend: negotiates X25519MLKEM768
final http:Client paymentService = check new ("https://payments.example.com:8443", {
    secureSocket: {
        cert: "<payment_service_cert_file>"
    }
});

// Legacy backend: falls back to a classical group
final http:Client customerService = check new ("https://customers.internal.example.com:8243", {
    secureSocket: {
        cert: "<customer_service_cert_file>"
    }
});

service /orders on orchestrationListener {
    resource function get [string customerId]/summary() returns json|error {
        json customer = check customerService->get("/customers/" + customerId);
        json payments = check paymentService->get("/payments?customer=" + customerId);
        return {customer, payments};
    }
}
```

## Verify the PQC leg

You can check the PQC leg in each pattern with `openssl s_client`, using OpenSSL 3.5 or later. Run two checks against the TLS server on that leg:

1. **Does it accept the hybrid group?** Offer only `X25519MLKEM768`. If the output shows `X25519MLKEM768`, the server supports it. This check doesn't show what the server picks when a client offers several groups.

   ```bash
   openssl s_client -connect <host>:<port> -tls1_3 -groups X25519MLKEM768 </dev/null 2>&1 | grep -i group
   ```

2. **Does it select the hybrid group?** Offer the full default list, as the integrator does. The output should show `X25519MLKEM768` as the negotiated group.

   ```bash
   openssl s_client -connect <host>:<port> -tls1_3 -groups X25519MLKEM768:x25519:secp256r1:secp384r1:secp521r1 </dev/null 2>&1 | grep -i group
   ```

## Test the patterns locally

You can test all patterns on your local machine. OpenSSL plays the PQC server, the legacy server, and the test clients, and the integrator runs between them.

:::info Prerequisites
- WSO2 Integrator 5.1
- OpenSSL 3.5 or later
- curl
:::

:::note
macOS ships LibreSSL as `openssl`, which doesn't support `X25519MLKEM768`. Install OpenSSL with Homebrew and put it first on your path:

```bash
brew install openssl@3
export PATH="$(brew --prefix openssl@3)/bin:$PATH"
openssl version   # must show 3.5 or later
```
:::

### Set up certificates

Create two self-signed test certificates, one for the backend server and one for the integrator:

```bash
mkdir pqc_bridge && cd pqc_bridge && mkdir certs
for n in server integrator; do
  openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
    -keyout certs/$n.key -out certs/$n.crt \
    -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
done
```

Run all later commands from the `pqc_bridge` folder.

Then create an integration project in WSO2 Integrator, using the `pqc_bridge` directory as the location.

### Test Pattern 1: Legacy client to PQC server

1. Start a PQC-only server in a second terminal. It accepts only the hybrid group, so any successful connection to it is a PQC connection.

   ```bash
   openssl s_server -accept 8443 -cert certs/server.crt -key certs/server.key \
     -tls1_3 -groups X25519MLKEM768 -www
   ```

2. Create the following integration in the project:

   ```ballerina
   import ballerina/http;

   listener http:Listener bridgeListener = new (9443, {
       secureSocket: {
           key: {certFile: "certs/integrator.crt", keyFile: "certs/integrator.key"}
       }
   });

   final http:Client backendClient = check new ("https://localhost:8443", {
       secureSocket: {cert: "certs/server.crt"}
   });

   service / on bridgeListener {
       resource function 'default [string... path](http:Request req)
               returns http:Response|error {
           return backendClient->forward(req.rawPath, req);
       }
   }
   ```

3. Run the integration.

4. Call the integrator as a legacy client that offers a classical group only. The response is the `s_server` status page. Because the server accepts only `X25519MLKEM768`, a response proves the outbound leg negotiated the hybrid group.

   ```bash
   curl -v --cacert certs/integrator.crt --curves X25519 https://localhost:9443/
   ```

5. Confirm the inbound leg is classical. The output shows `X25519`.

   ```bash
   openssl s_client -connect localhost:9443 -CAfile certs/integrator.crt \
     -groups X25519 </dev/null 2>&1 | grep -iE "temp key|negotiated tls"
   ```

6. Confirm a legacy client can't reach the PQC server directly. The handshake fails, which shows the bridge is needed.

   ```bash
   openssl s_client -connect localhost:8443 -groups X25519 </dev/null
   ```

### Test Pattern 2: PQC client to legacy server

1. Stop the PQC-only server and start a legacy server that accepts classical groups only:

   ```bash
   openssl s_server -accept 8243 -cert certs/server.crt -key certs/server.key \
     -tls1_3 -groups X25519:secp256r1 -www
   ```

2. Replace the contents of the integration code with the following:

   ```ballerina
   import ballerina/http;

   listener http:Listener bridgeListener = new (9443, {
       secureSocket: {
           key: {certFile: "certs/integrator.crt", keyFile: "certs/integrator.key"},
           protocol: {
               name: http:TLS,
               versions: ["TLSv1.3"]
           }
       }
   });

   final http:Client backendClient = check new ("https://localhost:8243", {
       secureSocket: {cert: "certs/server.crt"}
   });

   service / on bridgeListener {
       resource function 'default [string... path](http:Request req)
               returns http:Response|error {
           return backendClient->forward(req.rawPath, req);
       }
   }
   ```

3. Call the integrator as a client that offers only the hybrid group. The response is the `s_server` status page. The inbound leg can only have negotiated the hybrid group, and the legacy server can only have negotiated a classical one.

   ```bash
   printf 'GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' | \
     openssl s_client -connect localhost:9443 -CAfile certs/integrator.crt \
     -groups X25519MLKEM768 -quiet
   ```

4. Confirm the inbound group by name. The output shows `negotiated TLS1.3 group: X25519MLKEM768`.

   ```bash
   openssl s_client -connect localhost:9443 -CAfile certs/integrator.crt \
     -groups X25519MLKEM768 </dev/null 2>&1 | grep -i negotiated
   ```

### Test Pattern 3: Orchestration exposed over PQC TLS

This test uses two backends that can't overlap: one accepts only the hybrid group, and the other accepts only classical groups. It reuses the project and certificates from the earlier tests.

1. Create sample data for the two backends:

   ```bash
   mkdir -p data
   echo '{"id": "C001", "name": "Test Customer"}' > data/customer.json
   echo '{"customer": "C001", "lastPayment": 250.00}' > data/payments.json
   ```

2. Start the PQC backend in a second terminal. It accepts only `X25519MLKEM768` and serves files from the current folder.

   ```bash
   openssl s_server -accept 8443 -cert certs/server.crt -key certs/server.key \
     -tls1_3 -groups X25519MLKEM768 -WWW
   ```

3. Start the legacy backend in a third terminal. It accepts classical groups only.

   ```bash
   openssl s_server -accept 8243 -cert certs/server.crt -key certs/server.key \
     -tls1_3 -groups X25519:secp256r1 -WWW
   ```

4. Replace the contents of the integration code with the orchestration service:

   ```ballerina
   import ballerina/http;

   listener http:Listener orchestrationListener = new (9443, {
       secureSocket: {
           key: {certFile: "certs/integrator.crt", keyFile: "certs/integrator.key"},
           protocol: {
               name: http:TLS,
               versions: ["TLSv1.3"]
           }
       }
   });

   // PQC backend: accepts only X25519MLKEM768
   final http:Client pqcBackendClient = check new ("https://localhost:8443", {
       secureSocket: {cert: "certs/server.crt"}
   });

   // Legacy backend: accepts only classical groups
   final http:Client legacyBackendClient = check new ("https://localhost:8243", {
       secureSocket: {cert: "certs/server.crt"}
   });

   service /orders on orchestrationListener {
       resource function get summary() returns json|error {
           http:Response customerRes = check legacyBackendClient->get("/data/customer.json");
           http:Response paymentRes = check pqcBackendClient->get("/data/payments.json");
           json customer = check (check customerRes.getTextPayload()).fromJsonString();
           json payments = check (check paymentRes.getTextPayload()).fromJsonString();
           return {customer, payments};
       }
   }
   ```

5. Run the integration.

6. Call the integrator as a client that offers only the hybrid group:

   ```bash
   printf 'GET /orders/summary HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' | \
     openssl s_client -connect localhost:9443 -CAfile certs/integrator.crt \
     -groups X25519MLKEM768 -quiet
   ```

   The response combines the two backends' data:

   ```json
   {"customer": {"id": "C001", "name": "Test Customer"}, "payments": {"customer": "C001", "lastPayment": 250.00}}
   ```

7. Confirm the inbound group by name. The output shows `Negotiated TLS1.3 group: X25519MLKEM768`.

   ```bash
   openssl s_client -connect localhost:9443 -CAfile certs/integrator.crt \
     -groups X25519MLKEM768 </dev/null 2>&1 | grep -i negotiated
   ```

A combined response proves each leg. The PQC backend accepts only the hybrid group, and the legacy backend accepts only classical groups, so the integrator held one connection of each kind at the same time. The client offered only the hybrid group.

### Test Pattern 4: Orchestration exposed over non-PQC TLS

This test reuses the two backends from Pattern 3.

1. Replace the contents of the integration code with the orchestration service:

   ```ballerina
   import ballerina/http;

   listener http:Listener orchestrationListener = new (9443, {
       secureSocket: {
           key: {certFile: "certs/integrator.crt", keyFile: "certs/integrator.key"}
       }
   });

   // PQC backend: accepts only X25519MLKEM768
   final http:Client pqcBackendClient = check new ("https://localhost:8443", {
       secureSocket: {cert: "certs/server.crt"}
   });

   // Legacy backend: accepts only classical groups
   final http:Client legacyBackendClient = check new ("https://localhost:8243", {
       secureSocket: {cert: "certs/server.crt"}
   });

   service /orders on orchestrationListener {
       resource function get summary() returns json|error {
           http:Response customerRes = check legacyBackendClient->get("/data/customer.json");
           http:Response paymentRes = check pqcBackendClient->get("/data/payments.json");
           json customer = check (check customerRes.getTextPayload()).fromJsonString();
           json payments = check (check paymentRes.getTextPayload()).fromJsonString();
           return {customer, payments};
       }
   }
   ```

2. Run the integration.

3. Call the integrator as a legacy client that offers a classical group only:

   ```bash
   curl --cacert certs/integrator.crt --curves X25519 https://localhost:9443/orders/summary
   ```

   The response combines the two backends' data:

   ```json
   {"customer": {"id": "C001", "name": "Test Customer"}, "payments": {"customer": "C001", "lastPayment": 250.00}}
   ```

A combined response proves each leg. The PQC backend accepts only the hybrid group, and the legacy backend accepts only classical groups, so the integrator held one connection of each kind at the same time. The client offered only the classical group.

## Summary

WSO2 Integrator connects classical and post-quantum cryptography (PQC) services. Both HTTP listeners and clients present `X25519MLKEM768` as the default key exchange group and fall back to classical groups when they detect non-PQC peers.

- In Pattern 1, PQC protection applies to the outbound connection to the backend server.
- In Pattern 2, PQC protection applies to the inbound leg from PQC-enabled clients.
- Patterns 3 and 4 combine Patterns 1 and 2 into an orchestration layer.

For the best security in all of these scenarios, keep classical legs isolated within a protected internal network, and validate every PQC-secured path using OpenSSL 3.5 or later.
