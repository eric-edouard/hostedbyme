---
title: Encrypted phone connection
description: How a paired phone connects to the host over iroh, what the connection relay sees, and how requests and revocations are enforced.
code:
  - apps/server/src/host/connector/mac-link.ts
  - apps/server/src/host/connector/link-admission.ts
  - apps/server/src/host/connector/oauth.ts
  - apps/ios/Kit/Sources/MacLink/*.swift
  - apps/android/app/src/main/kotlin/com/ericedouard/life/maclink/*.kt
---

The phone connects to the host by the host's iroh public key over an encrypted tunnel. The host verifies that the caller's endpoint id is paired, then forwards each HTTP request to its local server, which verifies the access token.

A phone pairs once with the host by QR code, then sends each request over an encrypted iroh link, first through the connection relay and then directly. The example is an owner ask.

1. The QR code contains the host public key, connection relay address, code and secret.
2. The phone scans the QR code and stores the host key and relay address.
3. The phone sends the code, secret and endpoint id, then signs in to receive tokens.
4. Later, each request goes to the host public key through the connection relay.
5. The connection relay sees endpoints, timestamps and sizes. The request payload is encrypted.
6. When both devices can reach each other, iroh switches to a direct path.
7. The host checks the caller’s endpoint id against its paired list. Unknown ids are closed unread.
8. A paired id is not enough; each HTTP request also requires a valid access token.
9. Revoking a phone removes its id and sign-in, and closes its open connection.

## Pairing

The QR code contains the connector address, a 6-character code and a 32-byte random secret. For an iroh connection, it also contains the host's public key and the connection relay address. The code expires after 5 minutes or 5 wrong attempts.

1. The phone opens `life/pair/1` and sends the code, the secret and its endpoint ids. The host responds `ok` or `refused`, and admits those ids for sign-in.
2. The phone signs in with the same code and secret. This spends the code and pairs the ids.

An endpoint id is the public key of a device's iroh identity; iroh verifies that the caller holds the matching private key. An iPhone registers two ids (one for the app and one for its notification extension). Android registers one.

The 6-character code alone can authorize an ordinary app. Only the 32-byte secret grants `phone` permissions. Keep the QR code private while the code is valid.

## Connection relay visibility

| Visible to the connection relay | Hidden (encrypted) |
| --- | --- |
| Both IP addresses and endpoint ids | Requests and responses |
| Connection timestamps | Tokens |
| Traffic volume | Files and recordings |

The connection relay is n0's public iroh relay in Singapore, with its address fixed in code. iroh switches to a direct peer-to-peer path when both devices can reach each other; otherwise traffic stays on the connection relay.

## Request verification

| Check | Failure result |
| --- | --- |
| Caller endpoint id is paired | Connection closes with code 401 before any request is read |
| Host can read its paired id list | Connection closes with code 0 |
| Access token is valid | HTTP 401 or 403 |

The phone opens `life/1` and sends each HTTP request on its own stream. The host forwards the stream to its local HTTP port, where the access token is verified.

## Revoking a phone

One write removes the phone's sign-in, refresh token and paired endpoint ids. Its access token is refused on the next request. An open connection closes immediately, or within about 1 second if another process wrote the change. A voice request already accepted by the host can still finish.

## In the code

- `apps/server/src/host/connector/mac-link.ts`: iroh listener and endpoint id check
- `apps/server/src/host/connector/link-admission.ts`: paired endpoint id admission
- `apps/server/src/host/connector/oauth.ts`: pairing code, secret and token issuance
- `apps/ios/Kit/Sources/MacLink/MacLinkURLProtocol.swift`: iOS client transport
- `apps/android/app/src/main/kotlin/com/ericedouard/life/maclink/MacLink.kt`: Android client transport

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [Pair or remove a device](/docs/devices-and-connections/pair-or-remove-a-device#privacy-and-security).

More detail: [Encrypted phone connection](/docs/reference/how-it-works/private-connection).
