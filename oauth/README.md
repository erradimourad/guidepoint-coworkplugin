# Authenticated APIM gateway policies

**Author:** Mourad ERRADI

Use these templates with the [OAuth/Entra track](../README.md#track-1---oauthentra-protected-integration).
They configure the gateway, not the plugin ZIP. No live policy deployment or
Cowork authentication test is implied by these examples.

| File | Purpose |
| --- | --- |
| [apim-policy.xml](apim-policy.xml) | Entra token validation, delegated user checks, per-user throttling, backend OAuth acquisition, and explicit error responses |
| [ip-filter.fragment.xml](ip-filter.fragment.xml) | Optional APIM allowlist for Application Gateway source addresses, enabled only when explicitly included |
| [oauth-protected-resource.json](oauth-protected-resource.json) | Public, nonsecret MCP protected-resource metadata |

## Assumptions and boundaries

- A public-cloud, single-tenant Entra API exposes the delegated scope
  `Guidepoint.Access`, with v2 access tokens and the Microsoft 365 SSO
  configuration described in the main guide.
- The calling client is the Microsoft Enterprise token store,
  `ab3be6b7-f5df-413d-ac2d-abf1e3fd9c0b`, as in Microsoft's Cowork SSO reference.
  Do not substitute the Cowork host application's Conditional Access ID: these
  IDs serve different purposes.
- APIM already proxies the intended Guidepoint MCP backend. These files do not
  create the MCP API, choose its backend, configure routing, or register OAuth
  clients. Never accept a caller-provided backend URL.
- Application Gateway/WAF is the public entry point:

  ```text
  Cowork -> Application Gateway/WAF -> APIM -> Guidepoint MCP
  ```

  Filter confirmed Cowork egress ranges at Application Gateway. Restrict APIM
  to the Application Gateway path and keep Entra token validation in APIM.
- The backend example uses **one fixed Guidepoint Credential Manager
  connection**. Every admitted user acts as that Guidepoint account. Use it only
  for an explicitly approved single-user/shared-account integration. For
  per-user access, implement a trusted tenant/user-to-connection mapping and
  separate provider consent before rollout; the template does not supply one.
- Use an APIM tier supporting native MCP and `rate-limit-by-key`; Consumption
  is not supported for that combination. Confirm Credential Manager support
  for the selected gateway. Government clouds require their own endpoints and
  application identities; this is not a sovereign-cloud deployment template.

The policy validates JWTs cryptographically through `validate-azure-ad-token`;
decoding a JWT with `AsJwt()` alone would not authenticate it.

## 1. Replace the placeholders

Replace values in a deployment copy, not with secrets committed to Git. Escape
substitutions appropriately for XML or JSON.

| Placeholder | Replacement |
| --- | --- |
| `__TENANT_ID__` | Allowed Entra directory GUID, not `common` or `organizations` |
| `__API_CLIENT_ID__` | Application (client) ID of the API resource that protects this MCP endpoint |
| `__SSO_APPLICATION_ID_URI__` | Application ID URI returned by Microsoft 365 SSO registration; use no trailing slash |
| `__GUIDEPOINT_PROVIDER_ID__` | Existing APIM Credential Manager provider ID |
| `__GUIDEPOINT_CONNECTION_ID__` | Approved, connected backend connection ID; not supplied by the caller |
| `__PUBLIC_MCP_URL__` | Exact public HTTPS MCP URL on Application Gateway, matching `mcpServerUrl` in the plugin manifest |
| `__PROTECTED_RESOURCE_METADATA_URL__` | Exact public HTTPS URL serving the configured metadata JSON |
| `__APP_GATEWAY_SOURCE_IP__` | One Application Gateway source IP as seen by APIM, if using the optional fragment |
| `__APP_GATEWAY_SOURCE_RANGE_START__`, `__APP_GATEWAY_SOURCE_RANGE_END__` | Inclusive start/end of the dedicated Application Gateway subnet or another verified gateway source range as seen by APIM |

The resource API client ID is not the plugin app ID or `authorization.referenceId`.
That `referenceId` remains the Microsoft 365 auth configuration ID.

If you rename `Guidepoint.Access`, update the exposed Entra scope, SSO
registration, policy `scp` requirement, challenge, and metadata together. The
token's `scp` value is the short scope name; the challenge and metadata use the
full scope URI.

The validator checks the tenant's issuer/signing keys, token validity/lifetime,
audience, allowed calling client, `tid`, `ver=2.0`, and the delegated scope.
It accepts the API client ID or the SSO Application ID URI only as audiences for
the same API resource, following Microsoft's SSO reference. Inspect the actual
issued audience in a controlled test; never broaden it to Graph or arbitrary
applications to fix a sign-in failure.

Missing/invalid tokens and claim mismatches return 401. A validated token without
the required user object ID returns 403. App-only tokens with only `roles` do
not satisfy the required delegated `scp`.

## 2. Filter each network hop at the correct boundary

**Restricting APIM to Application Gateway is required; using an APIM `ip-filter`
policy to achieve or reinforce that restriction depends on the network design.**
IP restrictions never replace Entra token validation.

### Application Gateway versus APIM

| Boundary | Source to restrict | Recommended enforcement |
| --- | --- | --- |
| Cowork -> Application Gateway | Confirmed Cowork service egress ranges | Application Gateway WAF source-IP rule |
| Application Gateway -> private APIM | Gateway instance private addresses, normally from its dedicated subnet | Private connectivity and supported network controls; optional APIM IP fragment as defense in depth |
| Application Gateway -> public APIM | Gateway outbound public source address(es), after any routing/NAT | Restrict the APIM origin to those verified addresses; the APIM IP fragment can provide this gate |
| APIM -> Guidepoint | APIM's outbound path | Separate backend network and Guidepoint authentication controls |

If private connectivity and network rules already ensure only Application
Gateway can reach APIM, the APIM IP fragment can remain disabled. A private
endpoint alone does not establish that isolation: restrict other network
callers and disable public gateway access where supported. If APIM remains
publicly reachable, do not omit origin restrictions merely because WAF exists.
Otherwise a caller can bypass WAF by using the APIM origin directly.

Application Gateway creates a new connection to APIM. For a private backend,
it normally uses instance private IPs, **not** the gateway's frontend private
VIP or public IP. Allow the dedicated Application Gateway subnet range where
appropriate rather than pinning a single instance IP that may change during
scaling. Do not allow the entire virtual network. For a public backend, the
source is normally the gateway frontend public IP, but verify the actual
routing/NAT path before configuring the filter. See
[how Application Gateway routes requests](https://learn.microsoft.com/azure/application-gateway/how-application-gateway-works#how-an-application-gateway-routes-a-request).

### Obtain and validate Cowork ranges for WAF

1. Read [Cowork network endpoints](https://learn.microsoft.com/en-us/copilot/cowork/cowork-network-endpoints#ip-address-ranges-for-firewall-configuration).
   Microsoft refers to `PowerPlatformInfra` for Cowork service endpoint ranges.
   Retrieve that published list with this read-only command:

   ```powershell
   az network list-service-tags `
     --location northeurope `
     --query "values[?name=='PowerPlatformInfra'].properties.addressPrefixes[]" `
     --output tsv
   ```

   The command's location is the service-tag lookup location, not a filter
   proving that only that region will originate Cowork traffic.
2. The endpoint guidance does not explicitly guarantee that these are the
   complete source ranges for custom MCP calls. Confirm supported Cowork MCP
   egress CIDRs, geography, and failover coverage with Microsoft before enforcing
   them. Use an authenticated Cowork test and Application Gateway access logs
   to check the actual connecting source; observed IPs alone are not a complete
   production list.
3. Do not substitute Copilot Chat declarative-agent/federated-connector ranges
   without confirming applicability. The [static egress guidance](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-network-requirements)
   distinguishes Cowork.
4. On the MCP listener/path, configure WAF to **Block** requests whose
   `RemoteAddr` does **not** match the confirmed CIDRs (`IPMatch` with the match
   negated). Avoid an explicit **Allow** rule: it skips subsequent managed-rule
   enforcement. Review rule priority so earlier Allow rules cannot bypass the
   block. Enforcement requires WAF Prevention mode; validate the condition in
   logging first without weakening existing protections.
5. Keep the list current and account for the address families and limits
   supported by the selected WAF configuration. Do not assume IPv6 prefixes
   can be pasted into an IPv4-only IPMatch rule. A service-tag name itself is
   not a WAF IPMatch CIDR.

If the MCP egress list is not confirmed, retain Entra authentication and WAF
protection while resolving the network requirement; do not claim a guessed
allowlist is complete.

### Optional APIM fragment: allow Application Gateway, not Cowork

1. Verify the gateway source address/range APIM actually sees through safe
   gateway diagnostics and the deployed network configuration.
2. Create an APIM policy fragment named `guidepoint-app-gateway-sources`
   using [ip-filter.fragment.xml](ip-filter.fragment.xml).
3. Replace the `__APP_GATEWAY_SOURCE_*__` placeholders. Keep only the entries
   required: the single address, the range, or multiple verified entries.
   At least one entry must remain. `ip-filter` takes literal addresses or
   inclusive `<address-range from="..." to="..." />` bounds, not a CIDR or
   service-tag name as an `<address>`.
4. Insert this at the start of `<inbound>`, before token validation:

   ```xml
   <include-fragment fragment-id="guidepoint-app-gateway-sources" />
   ```

The fragment rejects other connection sources with 403 before local backend
credential acquisition. Gateway-originated requests still require a valid
user token. Keep `id="guidepoint-ip-filter"` for the supplied error handler.
The base template leaves this fragment disabled until explicitly included.

Never put Cowork's egress ranges in this APIM fragment for the proxied topology.
Do not authorize on an arbitrary `X-Forwarded-For`, gateway-name header, or
`User-Agent`: such headers are not proof that a request traversed your gateway.
Cover default hostnames, alternate routes, and any old anonymous proxy so none
can bypass the enforced origin restrictions.

## 3. Prepare backend OAuth securely

1. Enable the APIM system-assigned managed identity.
2. Configure and consent the approved Guidepoint OAuth Credential Manager
   connection, including provider-specific audience, callback, and refresh
   requirements.
3. Grant that managed identity access only to the intended connection through
   its Credential Manager access policy.
4. Set the fixed provider and connection placeholders in the template.

`identity-type="managed"` selects APIM's managed identity for permission to
retrieve the stored credential; it is **not** a Guidepoint managed-identity
login. Do not switch to `identity-type="jwt"` with the incoming MCP access token:
Credential Manager's JWT access mode requires its own documented audience and
claims.

Backend acquisition occurs after local frontend checks and throttling.
`ignore-error="false"` sends acquisition failures to `on-error`; null/empty
access tokens are also explicitly rejected. There is no fallback to a different
user, an old static token, or anonymous access.

Only then does APIM overwrite `Authorization` with the Guidepoint access token.
The Entra token must not be forwarded to Guidepoint. The default APIM
subscription-key header is removed from the backend request; also review any
custom credential header or query parameter already present in your API.

## 4. Merge and apply the policy safely

1. Stage a separate route with access denied and no live backend attached until
   the complete configuration is ready. Save the existing effective policies
   and revision/ETag through your normal change process.
2. Configure the Entra resource/SSO registration and assignment first. Set
   **Assignment required** on the API's Enterprise application where
   appropriate, assign only intended users/groups, and test that unassigned
   users cannot obtain/use access.
3. Replace all placeholders and optionally create/include the IP fragment.
   Enforce the Application Gateway-to-APIM origin restriction regardless of
   whether that fragment is used.
4. In APIM, open the target MCP server's **Policies** editor. Merge
   [apim-policy.xml](apim-policy.xml) at the scope that covers the entire exposed
   MCP route. Do not apply it only to one tool and assume discovery or the other
   tools are protected.
5. Review the **effective** global, product, API, and operation policies.
   The template puts local validation/throttling before inbound `<base />` so
   inherited actions do not run first in the local pipeline. Native MCP also
   has global processing: Microsoft documents global policies executing before
   MCP-server policies. Move any backend credential acquisition or forwarding
   out of earlier scopes, or put the authentication gate at that earlier
   boundary. Verify rejection happens before any backend access.
6. The template preserves inherited backend forwarding via `<backend><base />`.
   Check its effective forwarding policy keeps MCP response buffering off and
   uses suitable timeouts. For an HTTP proxy with an existing `forward-request`,
   its streaming configuration can be:

   ```xml
   <forward-request timeout="30" buffer-response="false" />
   ```

   This is a forwarding example, not an instruction to replace a native MCP
   backend pipeline. The timeout is a sample response-header wait limit, not a
   guaranteed total tool deadline. Preserve valid session/transport headers.
7. Remove any requirement for an additional APIM subscription key on this
   OAuth-only route only when the token gate is active and tested. Keep the
   diagnostic route separate; secure or retire any anonymous route that still
   injects the same backend identity.
8. Use APIM's policy editor/save validation, then run the acceptance checks
   below before making the route available in Cowork.

The template's error handler handles its own token, optional IP, throttle, and
credential-acquisition errors before inherited error handling. Other errors
remain subject to the existing `on-error` policy; review it to ensure failures
cannot become HTTP 200 success responses or expose credentials/internal details.
Backend HTTP responses do not automatically enter APIM's `on-error` pipeline.
Distinguish a downstream Guidepoint 401/403 from frontend token rejection when
diagnosing repeated sign-in prompts.

## 5. Publish protected-resource metadata

Serve the configured [oauth-protected-resource.json](oauth-protected-resource.json)
as `application/json` at the URL used in `__PROTECTED_RESOURCE_METADATA_URL__`.
For example:

```text
MCP endpoint: https://<gateway-host>/<mcp-path>
Metadata:    https://<gateway-host>/.well-known/oauth-protected-resource/<mcp-path>
```

The JSON `resource` must match the public Application Gateway MCP URL, including
its path, not the private/default APIM origin URL. Keep the
metadata route outside the authenticated MCP API so clients can discover it
without a bearer token. Serve only this nonsecret document there; do not make
the tools or a credential-management operation public. If IP restrictions also
cover metadata, ensure all required discovery callers can reach it.

Hosting the JSON is a separate configuration step; committing the file or
adding it to the plugin ZIP does not publish that route. This metadata advertises
an existing Entra authorization server; it does not create an OAuth provider
or an Entra Dynamic Client Registration endpoint.

## 6. Other required controls

- **Per-user throttling:** the sample allows 30 requests per 60 seconds, keyed
  by API ID plus validated tenant/user IDs. It counts requests that reach the
  policy, not only successful business operations; MCP lifecycle requests can
  consume the allowance. Adjust for measured usage. APIM distributed limits
  are approximate and gateway-local, not exact global quotas. The custom 429
  response provides a conservative 60-second `Retry-After`.
- **Pre-authentication abuse protection:** the per-user limiter runs only after
  JWT validation. Use suitable gateway/network/WAF controls for unauthenticated
  floods; do not key all legitimate users to one shared cloud egress address.
- **Tool permissions:** initially expose only `search_library` and
  `search_events` through the native MCP server's **Tools** configuration or
  a backend allowlist. Verify raw `tools/call` requests cannot invoke disabled
  account tools even when their names are known. If a configuration only hides
  discovery, add actual invocation authorization before proceeding.
  `Guidepoint.Access` grants gateway access, not automatic read-only enforcement.
- **MCP safety:** do not parse/rewrite responses using `context.Response.Body`,
  cache research results, or automatically retry registration/cancellation.
  The template does not inspect or transform request/response payloads; its
  `set-body` statements create explicit gateway error responses only.
- **Diagnostics:** log timestamps, status, latency, policy category, and
  correlation IDs through approved APIM diagnostics. Keep request/response
  payload logging at zero and redact credential headers, cookies, OAuth state,
  and sensitive research. Response `Cache-Control: no-store` does not turn off
  APIM cache policies or diagnostic logging; review inherited settings too.
  Do not return `LastError.Message` or tokens in error bodies.
- **Browser and network controls:** Cowork calls MCP from its service; CORS is
  not an authorization control and a wildcard CORS policy is not required.
  Configure TLS, provider/key-discovery egress, backend TLS validation, and any
  private-network/proxy restrictions separately.
- **Application Gateway forwarding:** preserve the incoming `Authorization`
  header until APIM validates it, and configure backend Host/SNI and trusted
  TLS certificates correctly. Do not disable backend certificate validation.
  Configure health probes against an approved non-data health endpoint that
  does not acquire Guidepoint credentials; do not make MCP operations anonymous
  just to satisfy a probe.
- **Session isolation:** ensure the backend binds sessions to the authorized
  identity as required. APIM token validation does not make an arbitrary
  `Mcp-Session-Id` trustworthy or supply per-user Guidepoint authorization.

## 7. Acceptance checks

These are required deployment tests, not locally verified runtime results.

| Request or scenario | Required outcome |
| --- | --- |
| Missing, malformed, tampered, or expired token | 401 and the configured bearer challenge; no backend access |
| Wrong tenant, issuer, audience, client, version, or delegated scope | 401; no backend access |
| Token with no user object ID | 403; no backend access |
| Disallowed Cowork source at Application Gateway, with WAF IP restriction enabled | WAF blocks before the request reaches APIM |
| Non-gateway source at APIM, with the APIM IP fragment enabled | 403; no backend access |
| Direct call to the APIM origin with an otherwise valid token | Blocked by network/origin controls; cannot bypass Application Gateway |
| Spoofed forwarded-IP or Cowork User-Agent header | Does not bypass IP or JWT validation |
| Correctly authorized user and allowed source | MCP initialization, discovery, and an approved read succeed |
| Unassigned user | Denied according to the configured Enterprise application assignment/access controls |
| Repeated allowed requests over the sample rate | 429 with `Retry-After`; do not expect an exact distributed threshold |
| Backend connection revoked, unavailable, or returning no token | Explicit failure, normally 502 from the template; no backend operation or identity fallback |
| Known disabled registration/cancellation tool name | Raw invocation rejected server-side; validate only with a no-side-effect test fixture or approved test account |
| Refresh and later use | Correct frontend/backend refresh or explicit reauthorization; no stale-token success |
| Metadata GET without credentials | Valid nonsecret metadata; tool endpoint remains protected |
| Initialization, GET/DELETE session operations, and direct tool calls | Every supported MCP entry point protected; no API/operation/global-policy bypass |

If native MCP scope behavior leaves any required entry point unprotected,
stop rollout and implement the gate at a supported enclosing boundary. A
successful local XML check is not proof of APIM policy-expression compilation,
native MCP scope coverage, token validity, IP behavior, or Cowork interoperability.

## References

- [Validate Entra tokens](https://learn.microsoft.com/azure/api-management/validate-azure-ad-token-policy)
- [IP filter policy](https://learn.microsoft.com/azure/api-management/ip-filter-policy)
- [Rate limiting by key](https://learn.microsoft.com/azure/api-management/rate-limit-by-key-policy)
- [Get authorization context](https://learn.microsoft.com/azure/api-management/get-authorization-context-policy)
- [Secure MCP servers in APIM](https://learn.microsoft.com/azure/api-management/secure-mcp-servers)
- [Expose and govern an existing MCP server](https://learn.microsoft.com/azure/api-management/expose-existing-mcp-server)
- [Cowork Entra SSO reference](https://learn.microsoft.com/en-us/copilot/cowork/cowork-connect-lob-api#configure-microsoft-entra-sso)
- [APIM error handling](https://learn.microsoft.com/azure/api-management/api-management-error-handling-policies)
- [Application Gateway backend connection behavior](https://learn.microsoft.com/azure/application-gateway/how-application-gateway-works#how-an-application-gateway-routes-a-request)
- [Application Gateway WAF custom rules](https://learn.microsoft.com/azure/web-application-firewall/ag/custom-waf-rules-overview)
