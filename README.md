# Guidepoint MCP in Microsoft 365 Copilot Cowork

**Author:** Mourad ERRADI

Setup and replication guide.
Microsoft is actively updating Cowork and its tooling;
confirm the linked documentation and your tenant's available features before
rollout.

## Recommendation and deliverables

**Use a Cowork plugin with a remote MCP connector.** This is a Microsoft 365 app
ZIP containing a unified app manifest, icons, and an optional research skill.
It connects directly to the existing MCP service; it does not host that service.
No new Foundry agent, REST-to-MCP conversion, or custom bot is needed for this
scenario.

Two independent tracks are supplied:

| Track | Source manifest | Purpose | Frontend authentication |
| --- | --- | --- | --- |
| 1: OAuth/Entra | [oauth/manifest.json](oauth/manifest.json) | Recommended production design **template**, not a deployed secure endpoint | `OAuthPluginVault`, referencing a real auth configuration |
| 2: Existing endpoint PoC | [poc/manifest.json](poc/manifest.json) | Explicitly approved, limited diagnostic demonstration only | `None` |

Both use the same [research skill](skills/guidepoint-research/SKILL.md) and
unbranded example icons under `assets`. Generated `build` ZIPs are **templates**:
replace publisher/legal metadata and the MCP URL for either track, plus the
auth reference for Track 1, before installation. They are not certified or
Marketplace-ready apps. Build outputs are generated locally and excluded from Git.

The sample app IDs differ so the two tracks can be distinguished. For a new
deployment, generate a new GUID per app, keep it stable across updates, and
increment `version` when updating a package. Do not install both tracks into the
same test conversation: they expose the same tool names.

### Other options

- **MCP-backed declarative agent:** appropriate if the target is a specialized
  agent in Copilot Chat rather than a Cowork-wide plugin. It uses a different
  MCP action/plugin manifest; do not substitute that format here.
- **Foundry/custom-engine agent:** useful when an application needs its own
  orchestration, runtime, or custom channel. A [Foundry MCP
  integration](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)
  is a separate integration, not a prerequisite.
- **Direct Guidepoint OAuth:** potentially useful when every user should consent
  directly with Guidepoint. It requires a Guidepoint-approved OAuth client,
  callback, audience, scopes, entitlements, and a tested Cowork-compatible flow.
  Verify that flow separately; gateway discovery alone does not establish it.

A local VS Code MCP configuration or Claude plugin ZIP is not the native
Microsoft 365 app manifest used in these tracks. Microsoft offers conversion
tools, but no conversion is needed for these supplied manifests.

## Endpoint configuration and validation

Use the following placeholder throughout this guide:

```text
https://<mcp-server-host>/<mcp-path>
```

Replace it with the exact HTTPS MCP URL provided by the service owner, including
its full path. Set `mcpServerUrl` in the selected manifest to that URL; do not
assume a supplied example endpoint belongs to your environment. For Track 1,
use the protected route. For Track 2, use only an explicitly approved diagnostic
route that permits anonymous access.

Before testing business operations, verify the MCP lifecycle:

| Check | Expected result |
| --- | --- |
| `initialize` | Successful response with a mutually supported protocol version |
| `notifications/initialized` | HTTP 202 |
| `tools/list` | Valid tool definitions; follow any pagination cursor |

The Guidepoint toolset can include `search_library`, `search_events`,
`get_user_registrations`, `register_event`, and `cancel_registration`. Confirm
the actual permitted tools in your environment.

**Security boundary:** successful anonymous discovery does not prove that
business calls succeed anonymously, or that they are safe. If the gateway
injects backend credentials, review who can invoke it and which account those
credentials represent. Knowing the endpoint URL is not access control.

This guide does not deploy Azure resources or configure tenant authentication.
Local protocol success is **not** a Cowork end-to-end pass. Validate installation,
sign-in, refresh, and authorized tool execution in the target tenant. Local
package checks do not replace Microsoft's package validation.

For each configured package, check the manifest schema, skill
reference/frontmatter, icon dimensions/transparency, and four-file ZIP layout.
The packaging commands below reject unresolved placeholders and refuse to
overwrite an existing ZIP. Complete Microsoft's platform/package validation
before installation.

## Prerequisites

- A Microsoft 365 work account with a Microsoft 365 Copilot license, Cowork access,
  and permission to use custom plugins in the target tenant.
- A test tenant/account and a named administrator for MCP consent/approval,
  plugin governance, and user/group assignment. Follow the current role
  requirements in [Microsoft's build guide](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development#prerequisites).
- A publicly reachable HTTPS MCP endpoint using TLS 1.2+ and Streamable HTTP,
  implementing `initialize`, `notifications/initialized`, `tools/list`, and
  `tools/call`. A local test does not establish Microsoft-cloud reachability.
- An approved Guidepoint account, MCP entitlement, and permission to use the
  intended data and identity model.
- PowerShell 7+ for the local packaging/validation commands below.
- Publisher name, working website/privacy/terms URLs, and approved
  icons. The sample icons are 192x192 color and 32x32 transparent/white outline.

**Authentication limitation:** the Cowork build guide explicitly says API-key
connector authentication is not yet available. Some other Microsoft tables list
`ApiKeyPluginVault`; its presence in a schema does not establish host support.
Do not base this implementation on that type, custom secret headers, or a key
embedded in the URL. Use OAuth/Entra, or the expressly limited anonymous PoC.
Do not assume DCR works simply because a manifest omits authentication.

## Track 1 - OAuth/Entra-protected integration

For gateway configuration, use the [APIM policy templates and setup
instructions](oauth/README.md). They cover token validation, Application Gateway
WAF filtering, APIM origin restrictions and an optional gateway-source IP
fragment, per-user throttling, backend credentials, protected-resource metadata,
and deployment checks. Configure Application Gateway and APIM separately; these
files are not plugin ZIP contents.

### 1. Agree the two identity boundaries

```text
Cowork user
  -> Microsoft Enterprise token store / Entra sign-in
  -> public Application Gateway/WAF MCP endpoint
  -> OAuth-protected APIM MCP route
  -> separately authorized Guidepoint OAuth connection
  -> Guidepoint MCP
```

Entra authenticates access to the gateway. It does **not** give the user a
Guidepoint subscription or create a per-user Guidepoint token.

Choose and obtain approval for one backend model before implementation:

| Backend model | Consequence |
| --- | --- |
| One fixed Guidepoint connection | All admitted callers act as that Guidepoint account; only acceptable with explicit provider and organization approval and appropriately restricted access |
| Per-user Guidepoint connections | Requires separately consented connections and a server-controlled mapping from validated tenant/user identity to the permitted connection |
| Direct user OAuth with Guidepoint | Requires a separately tested Guidepoint/Cowork OAuth integration; not supplied by an Entra gateway token |

Never let a caller select an arbitrary stored credential through an untrusted
connection ID, header, username, or query parameter. Keep writes disabled
server-side until identity isolation and confirmation requirements are proven.

### 2. Prepare a protected route without disrupting the PoC

Have the Azure owner stage a separate route with access denied **before**
attaching the live backend. Record its exact public MCP URL. Do not assume the
existing anonymous route becomes protected when the plugin manifest changes.

The existing service already speaks MCP: keep the server and proxy; no custom
REST adapter is required. Review inherited APIM policies and preserve streaming
and session behavior. Before activation:

1. Require and validate Entra bearer tokens on the MCP route, before acquiring
   or injecting the backend Guidepoint token.
2. Validate signature, trusted tenant/issuer, audience, lifetime, intended
   calling application, and delegated scope. Do not accept the mere presence
   of an `Authorization` header.
3. Implement the matching MCP protected-resource metadata and appropriate
   `WWW-Authenticate` challenges, as described in Microsoft's
   [gateway reference pattern](https://learn.microsoft.com/en-us/copilot/cowork/cowork-connect-lob-api#publish-the-mcp-route).
   Metadata may be public; tool operations may not.
4. Return 401 for unauthenticated/invalid-token requests and deny unauthorized
   users/scopes before any backend call. Apply rate limits and tool permissions.
5. Use Entra as the frontend authentication gate, not a second APIM subscription
   key that Cowork cannot supply through this connector.
6. Only after frontend authorization, obtain the approved Guidepoint token
   through the existing credential-management flow. Never forward the Entra
   token to Guidepoint as if it were a Guidepoint access token.
7. Preserve MCP/session headers and unbuffered responses. Do not copy a generic
   policy over a working gateway or unconditionally delete forwarding headers.
8. Restrict APIM to traffic through Application Gateway. Filter confirmed Cowork
   egress ranges at WAF; an optional APIM IP filter instead allows the gateway's
   source addresses as seen by APIM. If private networking already enforces this
   isolation, the APIM IP filter is defense in depth rather than a requirement.
   Keep token validation mandatory in either case.

Use the [APIM Credential Manager guide](https://learn.microsoft.com/azure/api-management/credentials-overview) for backend token management and
refresh details. A protected new route does not close an older anonymous route
that still injects the same backend identity. Before production, secure or retire
that old route in coordination with its existing consumers.

### 3. Register the Entra resource application

In the target tenant, the identity administrator:

1. Creates a single-tenant app registration for the protected MCP API.
2. Records the tenant ID and Application (client) ID.
3. Exposes a delegated scope, for example `Guidepoint.Access`, under an
   Application ID URI such as `api://<api-client-id>`.
4. Configures `api.requestedAccessTokenVersion` as `2`.

The scope admits use of this integration; it does not itself enforce read-only
tools or grant Guidepoint entitlements.

### 4. Create the Microsoft 365 auth configuration

Follow [Configure Microsoft Entra SSO](https://learn.microsoft.com/en-us/plugins/plugin-authentication-entra-sso)
and the Cowork-specific [LOB reference](https://learn.microsoft.com/en-us/copilot/cowork/cowork-connect-lob-api#configure-microsoft-entra-sso).
The manual portal path avoids requiring a CLI or placing secrets in files:

1. Open [Teams Developer Portal](https://dev.teams.microsoft.com/tools).
2. Select **Microsoft Entra SSO client ID registration**, then register a client.
   This is not the separate generic OAuth client registration.
3. Set **Base URL** to the protected public MCP URL, matching the connector URL.
4. Restrict usage to your organization and the OAuth-track app ID.
   If temporarily using **Any Teams app** during setup, bind the final app ID
   before distribution.
5. Supply the API app client ID and the delegated scope required by that API.
6. Save and record the returned **Microsoft Entra SSO registration ID**
   (auth config ID) and **Application ID URI**.
7. Add the returned URI to the API app's `identifierUris`, keeping existing
   required URIs. Configure the Web callback:

   ```text
   https://teams.microsoft.com/api/platform/v1.0/oAuthConsentRedirect
   ```

8. Under **Expose an API**, preauthorize the Microsoft Enterprise token store
   client `ab3be6b7-f5df-413d-ac2d-abf1e3fd9c0b` for the required delegated scope.
9. Finish gateway validation using the resource's actual token audiences.
   Microsoft's v2 reference checks the API client ID and SSO Application ID URI,
   expected tenant, `ver=2.0`, intended `azp`, and required `scp`.
10. Apply user/group assignment and tenant consent as required. Test an
    unassigned account as well as an assigned account.

The manifest uses `OAuthPluginVault` even for this Entra SSO configuration.
Its `referenceId` is the returned **auth config ID**, not the Entra client ID,
tenant ID, access token, or secret.

For generic third-party OAuth instead, follow the
[remote MCP OAuth configuration](https://learn.microsoft.com/en-us/plugins/configure-plugin-mcp-servers#use-oauth-authentication).
That flow documents `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`,
which differs from the Entra SSO callback above. Do not interchange callbacks or
reuse a Foundry callback without the provider's approval. Guidepoint also
requires the correct MCP audience; confirm the audience and callback requirements
with Guidepoint before configuring the flow.

### 5. Configure the OAuth manifest

Edit [oauth/manifest.json](oauth/manifest.json):

- Replace all `developer` values with approved publisher/legal values.
- Generate an app GUID for your organization and use it in the auth-config restrictions.
- Replace `mcpServerUrl` with the exact **protected** route URL.
- Replace `REPLACE_WITH_AUTH_CONFIG_ID` with the returned auth config ID.
- Keep `authorization.type` as `OAuthPluginVault`.

The example.com URL is intentionally non-operational for this integration.
Do not point this track at the anonymous PoC endpoint and call it secured.
Package and test using the shared steps below.

## Track 2 - Existing-endpoint diagnostic PoC

### 1. Obtain explicit owner approval

This track makes no Azure changes and requires no frontend sign-in. Use an
approved diagnostic endpoint in place of:

```text
https://<mcp-server-host>/<mcp-path>
```

It is **not production-ready**. Restrict distribution to the named tester and
time-box the test. Personal installation is a distribution setting, not endpoint
protection; anyone with network access may still attempt to call the route.
Do not use sensitive research in the initial demonstration.

The server may expose account tools, including registration/cancellation.
The included skill tells Cowork not to use account-changing tools, but is not an
enforced read-only allowlist. If the owner requires guaranteed read-only access,
stop until the gateway/backend actually restricts both discovery and invocation.
Do not use this package to demonstrate writes.

### 2. Configure the PoC manifest

Edit [poc/manifest.json](poc/manifest.json):

- Replace all `developer` fields with approved publisher/legal values.
- Generate a test app GUID, separate from Track 1.
- Set `mcpServerUrl` to the exact approved diagnostic endpoint URL.
- Keep `authorization` as `{ "type": "None" }`, with **no** `referenceId`.

The explicit `None` is deliberate: this track does not rely on implicit DCR.
If the endpoint later starts requiring authentication, stop and move to Track 1;
do not disable its protection or put secrets in the package to keep the PoC alive.

### 3. Package and demonstrate

Use the packaging and tenant-test instructions below. Start with a read-only
`search_library` or `search_events` request using an approved topic. Any future
test of account actions needs a separate approved scope and backend controls.

## Package and validate either track locally

Microsoft recommends [Work IQ Dev Tools (WIQD)](https://microsoft.github.io/wiqd/getting-started/build-a-plugin/)
for ongoing plugin authoring/lifecycle management. These supplied files use the
documented manual Microsoft 365 app-package format, so you can reproduce
the ZIP without installing tooling or modifying machine-wide configuration.
They are not a WIQD project: don't run `wiqd plugin provision` in this folder.

1. Clone or download this repository to your machine.
2. Replace the manifest placeholders as described for the chosen track.
3. Replace the unbranded example icons in `assets` with approved PNGs named
   `color.png` (192x192) and `outline.png` (32x32, white on transparent).
4. In PowerShell 7+, change to the repository root and run:

   ```powershell
   $ErrorActionPreference = 'Stop'
   $track = 'poc' # Use 'oauth' for Track 1.
   $manifestPath = Join-Path $PWD "$track\manifest.json"
   $manifestJson = Get-Content -LiteralPath $manifestPath -Raw
   $manifest = $manifestJson | ConvertFrom-Json
   if ($manifestJson -match 'REPLACE_WITH_|https://example\.com') {
       throw 'Replace publisher/legal and integration placeholders before installation.'
   }
   $build = New-Item -ItemType Directory -Path .\build -Force
   $zipPath = Join-Path $build.FullName "guidepoint-$track.zip"
   # Add exact approved files, not a wildcard over local configuration.
   Add-Type -AssemblyName System.IO.Compression
   $stream = [System.IO.File]::Open($zipPath, [System.IO.FileMode]::CreateNew)
   $zip = [System.IO.Compression.ZipArchive]::new(
       $stream, [System.IO.Compression.ZipArchiveMode]::Create, $false)
   try {
       $files = @{
           'manifest.json' = $manifestPath
           'color.png' = (Join-Path $PWD 'assets\color.png')
           'outline.png' = (Join-Path $PWD 'assets\outline.png')
           'skills/guidepoint-research/SKILL.md' = (
               Join-Path $PWD 'skills\guidepoint-research\SKILL.md')
       }
       foreach ($entry in $files.GetEnumerator()) {
           [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile(
               $zip, $entry.Value, $entry.Key) | Out-Null
       }
   }
   finally {
       $zip.Dispose()
   }
   $zipPath
   ```

   `CreateNew` deliberately refuses to overwrite an existing ZIP. Move the old
   output aside or choose a new output name when rebuilding. If packaging fails,
   remove only that incomplete output ZIP before retrying.

The ZIP must contain these files at its root, without a containing project folder:

```text
manifest.json
color.png
outline.png
skills/guidepoint-research/SKILL.md
```

ZIP entry names use `/` as required for package portability; local paths use
Windows separators. Only these four files are packaged, never local credentials,
the existing Guidepoint environment, or diagnostic outputs.

Both manifests target **1.29** and omit `mcpToolDescription`: Cowork dynamically
discovers tools. Do not downgrade to 1.28 without providing the tool-description
file that older schema requires. This package format uses
`agentConnectors[].toolSource.remoteMcpServer.authorization.referenceId`, not the
`reference_id` spelling used in declarative-agent MCP action manifests.

The command checks JSON syntax and unresolved placeholders, not the complete
manifest schema. Use the manifest's `$schema` diagnostics in VS Code and run
Microsoft's app-package validation in
[Developer Portal](https://dev.teams.microsoft.com/tools/store-validation).
Schema success alone does not check every platform rule, legal URL availability,
tenant consent, or runtime compatibility.

Do not use PowerShell 7's `Test-Json` as the schema validator for this guide:
the published schema declares Draft 4, whose meta-schema fails to parse in the
PowerShell validator tested here. Do not edit Microsoft's schema to conceal
that validator incompatibility.

## Install and test in a Cowork tenant

Perform these steps in the target tenant; they are not completed tests.

1. Have the administrator confirm licensing, custom plugin availability, MCP
   approval/consent, and any tenant restrictions. Information Barriers and
   sovereign-cloud/mobile support can affect availability; use a supported web
   test experience and check current Microsoft guidance.
2. Open **Copilot Cowork > Plugins > Add > Upload** and select the configured
   ZIP. If your tenant presents **Sources & Skills > Plugins**, use that entry.
3. Inspect the publisher, included research skill, and connector URL/auth type.
4. On the plugin detail page choose **Share > Only you > Publish** for the
   initial personal test. If upload or publishing is unavailable, have the
   administrator use the supported organizational upload flow; do not bypass
   tenant policy.
5. Start a new conversation and enable only the intended track.
6. For Track 1, complete the connector's Entra sign-in/consent. A prior SSO session
   may avoid a new prompt; verify actual authorized requests rather than relying
   on whether a login screen appears. Track 2 intentionally has no frontend login.
7. Use a prompt such as:

   > Use Guidepoint to search for recent semiconductor supply-chain events.
   > Return a short evidence table with titles, dates, and source links.
   > Do not register for or cancel anything.

8. Inspect the tool activity: discovery alone is not success. Confirm a relevant
   read tool was called and returned valid data, and that no account-changing
   tool ran. An empty successful search is distinguishable from a tool error;
   use a known, authorized test topic to verify expected data.
9. Record sanitized evidence: UTC time, package version/app ID, test account
   role (not credentials), tool name, expected/actual result, and safe correlation
   IDs. Do not log research payloads, tokens, cookies, or consent URLs.

### Acceptance checklist

| Test | Required result |
| --- | --- |
| ZIP/schema/platform validation | No errors; correct manifest, icons, skill paths, endpoint, and auth type |
| Microsoft-cloud MCP discovery | Cowork lists the expected permitted tools |
| Authorized read | Correct source-backed data, not just HTTP 200; no MCP error or `isError: true` |
| Missing/expired/wrong-audience token (Track 1) | Gateway rejects before acquiring/using backend credentials |
| Wrong tenant, client, scope, or unassigned user (Track 1) | Denied before a Guidepoint operation |
| Token refresh (Track 1) | Subsequent reads work after normal expiry, or a clear reauthorization flow occurs |
| Backend Guidepoint authorization expiry | Managed refresh or explicit error; no silent identity substitution |
| Two authorized users (Track 1) | Approved backend identity model and data isolation verified |
| Write safety | Initial demo never invokes registration/cancellation; production restrictions enforced server-side |
| Plugin removal/disable | New sessions no longer use it; endpoint authorization remains independently enforced |

Negative token/identity tests should use an approved test client and test accounts,
not stolen tokens or a production account revocation. No account-changing test is
required for this research-only demonstration.

### Roll out after acceptance

- Do **not** share the anonymous PoC tenant-wide.
- For the authenticated track, use the Microsoft 365 admin center's
  **Agents > Tools** governance/registry flow, upload/approve the package where
  needed, and install it for the intended test users/groups before wider rollout.
- Direct sharing with specific people and organization-wide catalog publication
  are different operations; organization-wide publication requires admin approval.
- Each recipient completes any required connector sign-in/consent. Distribution
  does not grant Guidepoint rights or enforce per-user backend mapping.
- For ongoing development, create a WIQD project and follow its documented
  source-validation, provisioning, packaging, package-validation, and sharing
  lifecycle. Keep the environment/scope consistent; do not assume local personal
  provisioning is shareable.

### Troubleshooting and rollback

| Symptom | Check |
| --- | --- |
| Upload rejects package | Microsoft 365 unified schema 1.29; no extra outer directory; icons and skill present; no unsupported root properties |
| Tools absent | Plugin enabled in a new conversation; exact HTTPS route; Microsoft-cloud reachability; successful `initialize` and `tools/list` |
| 401/sign-in loop (Track 1) | Auth config ID versus Entra client ID; base URL/app/org restrictions; consent; issuer/audience/scope; SSO callback and preauthorization |
| APIM asks for a subscription key | Track 1 frontend needs supported OAuth/Entra, not an additional key Cowork cannot supply |
| HTTP 403 | Identify the denying boundary from safe gateway/provider diagnostics; distinguish frontend authorization from downstream Guidepoint entitlement/network rules |
| HTTP 200 but no usable answer | MCP error object or `isError`, source results, schema mismatch, empty payload, or upstream OAuth failure |
| Works locally but not in Cowork | Cloud network path, host auth/transport support, forwarded-request characteristics, and token audience; don't blindly remove headers |
| Later requests fail | Both frontend token refresh and backend Guidepoint Credential Manager status |
| Skill appears read-only but writes remain visible | Skill instructions are not server authorization; filter/enforce tools at the service |

To undo a personal test, remove the plugin or disable it and start a new
conversation. Administrators can block/unassign a distributed app. Do not
revoke a shared Guidepoint connection without coordinating existing consumers.
Removing the PoC plugin does **not** close its public gateway; arrange gateway
retirement or protection separately. Never roll back the secure track by
changing authentication to `None`.

## Microsoft references

- [Build plugins for Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development)
- [Configure remote MCP servers](https://learn.microsoft.com/en-us/plugins/configure-plugin-mcp-servers)
- [Build a Cowork plugin for a line-of-business API](https://learn.microsoft.com/en-us/copilot/cowork/cowork-connect-lob-api)
- [Configure Microsoft Entra SSO](https://learn.microsoft.com/en-us/plugins/plugin-authentication-entra-sso)
- [Customize Cowork / upload and share](https://learn.microsoft.com/en-us/copilot/cowork/cowork-customize)
- [Manage Cowork plugins](https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-plugins)
- [WIQD plugin lifecycle](https://microsoft.github.io/wiqd/getting-started/build-a-plugin/)
- [MCP-backed declarative agent alternative](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/build-mcp-plugins)
