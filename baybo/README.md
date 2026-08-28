# Baybo Privacy Policy

**Effective date: August 28, 2026**

Baybo is a companion app for a Baybo gateway controlled by the user. Most app
data, including conversations, attachments, projects, and agent output, is
stored on the user's own gateway and on the user's device. Baybo does not sell
personal data, serve advertising, or track users across apps or websites.

This policy explains what the Baybo iOS app and the Baybo-operated relay and
push service process. A separately operated or self-hosted gateway or relay may
have its own privacy practices.

## Information processed

### On the device

The app may store or process:

- the gateway address and credentials needed to connect to it;
- cryptographic device identity, pairing records, encryption keys, and a stable
  device identifier derived from a public key;
- an Apple Push Notification service (APNs) device token and notification
  preferences;
- locally cached conversation data, drafts, settings, and downloaded or
  uploaded attachments; and
- photos, files, or camera input only when the user chooses an attachment,
  saves an image, or scans a pairing QR code.

### On the user's gateway

The user's Baybo gateway processes the content the user asks it to process,
which can include messages, attachments, agent output, projects, scheduled
jobs, and related metadata. The Baybo developer does not receive this plaintext
through the relay service. The person or organization operating the gateway
controls its storage, models, tools, and retention.

### Baybo-operated relay and push service

When the built-in relay and push service is used, it processes the metadata
needed to connect the app to a gateway and deliver notifications. This can
include:

- source IP address, connection time, traffic class, byte counts, and opaque
  relay routing identifiers;
- a stable device identifier derived from the device's public key;
- APNs token and environment;
- gateway public-key and request-authentication fields;
- an opaque per-conversation notification-collapse identifier; and
- encrypted relay frames and encrypted notification-preview payloads.

The service cannot read conversation text, attachment contents, session IDs,
or notification-preview plaintext carried through the encrypted relay path.
It can observe network metadata such as timing, direction, and ciphertext size.

### Support

If the user contacts support through GitHub Issues or email, Baybo processes
the information the user chooses to provide. GitHub processes activity on its
service under GitHub's own privacy terms. GitHub Issues are public; users should
not post access tokens, pairing codes, private conversation content, or other
secrets there.

## How information is used

Information is used only to:

- pair and authenticate the app with the user's gateway;
- sync conversations and carry out actions requested by the user;
- relay encrypted traffic and deliver encrypted push notifications;
- prevent abuse, enforce service limits, diagnose failures, and secure the
  service; and
- respond to support and privacy requests.

## Sharing

Baybo does not sell personal information and does not use it for advertising or
cross-app tracking. Information may be disclosed only to:

- Apple, to deliver notifications through APNs;
- infrastructure providers that host or protect the relay service;
- the user's chosen gateway, model providers, and tools, as directed by the
  user or gateway configuration;
- GitHub, if the user chooses GitHub for support; or
- authorities or other parties when required by law or necessary to protect
  users, the service, or legal rights.

Apple receives the APNs token, encrypted notification fields, a generic
fallback notification, and delivery metadata. Apple does not receive the
Baybo notification decryption key from the relay service.

## Permissions

- **Camera:** used only to scan a pairing QR code.
- **Local Network:** used to connect to a Baybo gateway on the user's local
  network.
- **Photos:** used only when the user selects an image or explicitly saves one.
- **Notifications:** used to notify the user when requested work completes.

The user can change these permissions at any time in iOS Settings.

## Retention and deletion

- Data on the user's gateway remains under the gateway operator's control and
  retention settings.
- Local caches and settings remain on the device until removed by the app or
  the user. Logging out removes the current pairing record and its push key,
  but intentionally keeps the stable device identity and gateway-specific
  caches so the same gateway can be restored after pairing again. Deleting the
  app removes its app container; retention of Keychain items is also governed
  by iOS.
- The Baybo-operated push service keeps the active APNs binding in memory. It
  can be removed when the service restarts, APNs reports an invalid token, or an
  operator removes it; the user's gateway may register it again while push is
  enabled.
- Under the current service configuration, operational logs are retained for
  up to 14 days. Hourly traffic records containing routing identifiers, source
  IPs, request or send counts, and byte counts are retained for up to 60 days.
  These records do not contain message or attachment plaintext.

To stop future notification processing, disable notifications in iOS Settings
and log out of Baybo. To request access to or deletion of metadata held by the
Baybo-operated relay, email [booiris02@gmail.com](mailto:booiris02@gmail.com).
We may ask for enough information to locate the relevant record and will not
request an access token or pairing secret. Some records may be retained when
required for security, fraud prevention, or legal compliance.

Baybo does not provide a developer-operated user account, so there is no
separate hosted account to delete.

## Security

Relay conversations and attachments use end-to-end encrypted channels between
the app and the user's gateway. Notification previews are encrypted by the
gateway and decrypted on the device. Credentials and cryptographic keys are
stored using the iOS Keychain where applicable. No system can be guaranteed
completely secure, and users are responsible for securing their own gateways
and any third-party model or tool credentials.

## Children

Baybo is not directed to children under 13, and the developer does not knowingly
collect personal information from children. If a parent or guardian believes a
child has provided information to the Baybo-operated service, please contact us
at the address below.

## International processing

Relay and infrastructure providers may process metadata in countries other
than the user's country. Appropriate safeguards are used where required by
applicable law.

## Changes

This policy may be updated when Baybo's data practices or legal obligations
change. The effective date at the top of this page will be updated when a new
version is published.

## Contact

- Privacy: [booiris02@gmail.com](mailto:booiris02@gmail.com)
- Support: [Baybo GitHub Issues](https://github.com/booiris/baybo/issues)
