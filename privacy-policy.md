# Privacy Policy — Chatwork業務アシスタント

**Last Updated: June 3, 2026**

---

## Overview

Chatwork業務アシスタント ("the Extension") is a browser extension that helps users manage unreplied messages on Chatwork. This policy explains what data the Extension accesses, how it is used, and how it is stored.

---

## Data Collection and Use

### Data Stored Locally

All data processed by the Extension is stored exclusively in your browser's local storage (`chrome.storage.local` / `browser.storage.local`). **No data is transmitted to the developer or any third-party servers.**

The following data may be stored locally:

| Data | Purpose |
|---|---|
| Chatwork API token | Authenticating requests to the Chatwork API |
| Google OAuth access token / refresh token | Authenticating requests to Google Sheets API (optional feature) |
| Chatwork message cache (body, sender, timestamp, room ID) | Detecting unreplied messages without repeated API calls |
| Reaction data (message ID, reaction type, account ID) | Determining whether a message has been acknowledged via reaction |
| Alert and filter settings | Persisting user preferences across sessions |
| Tab visibility and ordering settings | Persisting UI layout preferences |

### External Services

The Extension communicates only with the following services, solely to provide its stated functionality:

| Service | Endpoint | Purpose |
|---|---|---|
| Chatwork REST API | `api.chatwork.com` | Fetching messages, rooms, and account info |
| Chatwork Web App | `www.chatwork.com` | Fetching past messages and reaction data not available via the official API |
| Google Sheets API | `sheets.googleapis.com` | Reading and writing spreadsheet data (optional, requires user configuration) |
| Google OAuth | `accounts.google.com` | Authenticating with Google (optional, requires user configuration) |

---

## Data Sharing

The Extension does **not**:

- Sell, share, or transmit any user data to third parties
- Send any data to the developer's servers
- Use data for advertising or analytics purposes
- Collect data beyond what is necessary for the Extension's functionality

---

## Permissions

The Extension requests the following browser permissions:

| Permission | Reason |
|---|---|
| `storage` | Storing settings and message cache locally in the browser |
| `alarms` | Scheduling periodic background checks for unreplied messages |
| `notifications` | Displaying browser notifications when new unreplied messages are found |
| `tabs` | Detecting open Chatwork tabs and opening the settings page |
| `identity` | OAuth authentication with Google (only when Google Sheets integration is configured) |
| `scripting` | Injecting a script into Chatwork pages to intercept network requests and retrieve reaction data not available through the official API |

---

## Data Retention and Deletion

- All data is stored in your browser's local storage and is never sent externally.
- Data is automatically removed when you uninstall the Extension.
- You can manually clear all stored data at any time from the Extension's settings page.

---

## Google API Scopes

When the optional Google Sheets integration is enabled, the Extension requests the following Google API scope:

- `https://www.googleapis.com/auth/spreadsheets` — Read and write access to Google Sheets, used solely to check and update task completion status in the configured spreadsheet.

The Extension's use of Google user data complies with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

---

## Children's Privacy

The Extension is not directed at children under the age of 13 and does not knowingly collect data from children.

---

## Changes to This Policy

If this policy is updated, the "Last Updated" date at the top of this page will be revised. Continued use of the Extension after changes constitutes acceptance of the updated policy.

---

## Contact

If you have any questions about this privacy policy, please contact:

Email:coldrops789@gmail.com

---

*This extension is an independent tool and is not affiliated with or endorsed by Chatwork Co., Ltd. or Google LLC.*
