# Privacy Policy

**ocSHELL — iOS App**
**Effective date:** March 29, 2026
**Last updated:** March 29, 2026

## 1. Introduction

This Privacy Policy describes how ocSHELL ("the App"), developed by eab solutions, handles your data. We are committed to protecting your privacy. The App is designed to operate without collecting, transmitting, or storing your personal data on any server we control.

## 2. Data We Do NOT Collect

- We do not collect personal information
- We do not collect usage analytics or telemetry
- We do not use tracking technologies, advertising identifiers, or cookies
- We do not share, sell, or transfer any user data to third parties
- We do not operate any backend servers that receive your data

## 3. Data Stored on Your Device

The App stores the following data locally on your device using Apple's CoreData framework and iOS Keychain:

| Data | Storage | Purpose |
|------|---------|---------|
| Gateway connection details (host, port, nickname) | CoreData | Connecting to your gateway |
| Gateway authentication token | iOS Keychain | Secure authentication |
| Device signing key (Ed25519) | iOS Keychain | Connection signing |
| Channel tokens | iOS Keychain | Channel authentication |
| Agent configurations | CoreData | Agent management |
| Chat messages and images | CoreData | Chat history |
| Task data | CoreData | Task management |
| Global variables | App Group UserDefaults | Shortcuts integration |

All sensitive credentials (tokens, private keys) are stored exclusively in the iOS Keychain, which is encrypted by the operating system.

## 4. Network Communication

The App communicates exclusively with your self-hosted OpenClaw Gateway over a WebSocket connection. This connection is initiated by you and directed to a server you own or control. We have no access to, knowledge of, or control over this communication.

We recommend securing your gateway connection via Tailscale VPN or SSL/TLS encryption.

## 5. Device Permissions

The App may request the following iOS permissions, depending on which features and device actions you enable:

| Permission | Purpose |
|------------|---------|
| Calendars | Create, read, update, delete calendar events |
| Reminders | Create, read, complete, delete reminders |
| Contacts | Search, create, update, delete contacts |
| Location | Provide location data to agents, geocoding |
| Photos | Save images, access photo library |
| Camera | QR code scanning |
| HomeKit | Control smart home devices |
| Health | Read health and fitness data |
| Notifications | Local notifications for incoming messages |
| Local Network | Discover gateway on local network |
| Music | Control media playback |

All permissions are optional and requested only when the corresponding feature is used. Permissions can be revoked at any time in iOS Settings. Device action permissions are additionally controllable per agent within the App.

## 6. Optional "Green Server" Subscription

If you subscribe to the optional "Green Server" In-App Purchase, the transaction is processed entirely by Apple. We do not receive or store any payment information. CO2 calculations are performed locally on your device.

## 7. Third-Party Services

The App itself does not integrate any third-party analytics, advertising, or tracking services. Your OpenClaw Gateway may connect to third-party AI model providers (e.g., OpenAI, Anthropic, Moonshot) — these connections are configured and managed by you on your own server and are subject to those providers' respective privacy policies.

## 8. Children's Privacy

The App is not directed at children under the age of 17. We do not knowingly collect data from children.

## 9. Data Deletion

Since all data is stored locally on your device, you can delete all App data at any time by:

- Deleting the App from your device (removes all CoreData and Keychain entries)
- Using iOS Settings to clear the App's data

No server-side data deletion is necessary because we do not store any data on our servers.

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted in this repository with an updated effective date.

## 11. Contact

If you have questions about this Privacy Policy, contact us at:

**eab solutions**
Email: support@eab-solutions.net
