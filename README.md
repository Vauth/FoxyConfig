# FoxyVPN Config

This repository hosts [`config.json`](config.json), which dynamically supplies API endpoints, edge relayer routing, HTTP headers, user agents, and protocol configurations across all FoxyVPN network layers. Whenever Mozilla or Fastly updates rules, endpoints, or challenge mechanisms, updating this repository instantly updates all installed clients without requiring an app update or rebuild.

<br>

## Delivery Endpoints

The FoxyVPN client automatically pulls configuration with built-in CDN redundancy and atomic local caching:

| Tier | Provider | URL |
| :--- | :--- | :--- |
| **Primary** | GitHub Raw | `https://raw.githubusercontent.com/Vauth/FoxyConfig/main/config.json` |
| **Fallback** | jsDelivr CDN | `https://cdn.jsdelivr.net/gh/Vauth/FoxyConfig@main/config.json` |

<br>

## Live Endpoint Status

<!-- foxy-config-status-start -->
### ✅ `controlPlane`

| Target URL | HTTP Status | Fastly Status | Protocol |
| :--- | :---: | :---: | :---: |
| `https://api.accounts.firefox.com/v1/recovery_email/status` | `HTTP 401` | 🛡️ Passed | `HTTP/2` |
| `https://accounts.firefox.com/` | `HTTP 200` | 🛡️ Passed | `HTTP/2` |

### ❌ `guardian`

| Target URL | HTTP Status | Fastly Status | Protocol |
| :--- | :---: | :---: | :---: |
| `https://vpn.mozilla.org/` | `HTTP 301` | 🛡️ Passed | `HTTP/2` |
| `https://vpn.mozilla.org/api/v1/fpn/status` | ERR | ⚠️ Timeout | `UNKNOWN` |

### ✅ `solver`

| Target URL | HTTP Status | Fastly Status | Protocol |
| :--- | :---: | :---: | :---: |
| `https://api.accounts.firefox.com/` | `HTTP 200` | 🛡️ Passed | `HTTP/2` |

### ✅ `browser`

| Target URL | HTTP Status | Fastly Status | Protocol |
| :--- | :---: | :---: | :---: |
| `https://accounts.firefox.com/?context=fx_desktop_v3&service=sync&action=email` | `HTTP 200` | 🛡️ Passed | `HTTP/2` |

### ✅ `services`

| Target URL | HTTP Status | Fastly Status | Protocol |
| :--- | :---: | :---: | :---: |
| `https://product-details.mozilla.org/1.0/firefox_versions.json` | `HTTP 200` | 🛡️ Passed | `HTTP/2` |

<details>
<summary><b>🔍 Failure Details & Diagnostic Logs</b></summary>

#### ❌ `guardian` -> `https://vpn.mozilla.org/api/v1/fpn/status`
- **HTTP Status**: `None`
- **Error**: _ssl.c:1001: The handshake operation timed out
- **Headers Sent**:
  ```json
  {
    "User-Agent": "MozillaVPN/2.24.0 (sys:android 16)",
    "Accept": "application/json",
    "Accept-Encoding": "identity",
    "Cache-Control": "max-age=0"
  }
  ```
</details>
<!-- foxy-config-status-end -->

<br>

## Configuration Schema (v2)

The configuration file is structured into modular components matching the client's internal network layers:

| Field | Type | Description |
| :--- | :--- | :--- |
| `version` | `integer` | Schema version identifier. |
| `endpoints` | `object` | Target API endpoints for token provisioning, authentication, manifests, and connectivity probes. |
| `endpoints.guardian` | `object` | Mozilla VPN Guardian token endpoints. |
| `endpoints.controlPlane` | `object` | Firefox Accounts authentication and OAuth endpoints. |
| `endpoints.serverList` | `string` | Mozilla Remote Settings server list bucket URL. |
| `endpoints.productDetails` | `string` | Mozilla Firefox releases manifest URL for dynamic user-agent derivation. |
| `endpoints.exitCheck` | `string` | Diagnostic egress IP and WireGuard exit node verification URL. |
| `endpoints.latencyProbe` | `string` | Connectivity and latency measurement probe URL. |
| `relayerRoutes` | `array` | Service categories routed through edge relayers upon regional blocks or censorship. |
| `relayers` | `object` | Available Edge Relayer proxy worker hostnames or URLs. |
| `failoverCodes` | `array` | HTTP response codes that trigger edge relayer failover. |
| `controlPlane` | `object` | Headers and protocols for Firefox Accounts authentication and OAuth requests. |
| `guardian` | `object` | Headers for Mozilla Guardian VPN token provisioning. |
| `solver` | `object` | Headers for automated Fastly bot challenge solving (proof-of-work, PAT, post-backs). |
| `browser` | `object` | Headers applied to the in-app authentication browser (WebView). |

<br>

## Dynamic Template Variables

Client apps dynamically interpolate device-specific parameters into header values at runtime (case-insensitive):

| Variable | Aliases | Replaced With | Example |
| :--- | :--- | :--- | :--- |
| `{android_version}` | `${android_version}`, `{os_version}`, `${os_version}` | Device's Android OS release string | `14`, `15`, `16` |
| `{android_sdk}` | `${android_sdk}` | Device's Android API SDK level | `34`, `35`, `36` |

> [!TIP]
> If a header string contains no template variables, it is used as a static literal without modification.

<br>

## How the Client Handles Updates

1. **First Launch & App Start**: The client checks for an updated configuration asynchronously immediately upon opening (both before and after authentication).
2. **App Resume**: Configuration refresh is triggered each time the user brings the app to the foreground.
3. **Self-Healing on HTTP 406**: If Mozilla's edge bot-protection challenges or rejects an active request with HTTP 406, the client triggers a remote configuration refresh automatically.
4. **Offline Resilience**: The client stores the last successfully fetched configuration atomically on disk. If the network or remote repository is unreachable, it seamlessly falls back to the saved offline configuration, or to the local offline defaults.

<br>

## Edge Relayer Infrastructure

Community and private relayers can be deployed to bypass regional censorship without routing tunnel traffic through third parties. See the [Relayer Docs](https://github.com/Vauth/FoxyVPN/tree/main/relayer) in the FoxyVPN repository.


<br>

## Privacy & Safety

- **Public Strings Only**: This repository only distributes standard HTTP request headers, public API URLs, and protocol settings.
- **No Executable Code**: The configuration file is pure JSON data parsed strictly by key; it cannot run scripts or executable instructions.
- **Zero Telemetry**: The client performs a standard anonymous HTTP GET request to GitHub/jsDelivr and transmits zero user credentials, identifiers, or usage analytics.
