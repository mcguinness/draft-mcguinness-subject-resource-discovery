# Simplifying OAuth Token Exchange Target Service Discovery

Design proposal for the next revision of [Target Service Discovery -02](https://datatracker.ietf.org/doc/html/draft-mcguinness-token-xchg-target-svc-disco-02). The local editor's copy also includes Rich Authorization Requests (RAR). The requirements below are proposed changes. Section references are to [Grant Catalog -02](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-grant-catalog-02) (19 December 2026) and [ID-JAG -06](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06) (31 October 2026).

## Decision

Define a target as **one combination of parameters the client can use together**. Let the authorization server return several alternatives for the same audience and resource. Remove the uniqueness rule and the requirement to merge scopes.

A client should be able to select an item from a list, copy its exchange parameters, narrow its scopes if it needs less, and add any proof or authorization details required by the applicable profile. It should never need to fetch a catalog, resolve a catalog entry ID, or infer which permissions go together.

The proposal keeps the -02 `resource` syntax and request parameters. It changes the token type member, the tenant hints, and the caching and client identification rules. "Changes from -02" lists every change.

### Proposed abstract

This specification defines an OAuth endpoint where a client presents a subject token to learn which targets it can request through OAuth Token Exchange. Each result identifies an audience, a requested token type, and, when applicable, resources and scopes. The authorization server selects results for the requesting client and subject. It evaluates the actual request when the client exchanges the token.

## Why the current rule fails

[Grant Catalog Section 3.3, Figure 2](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-grant-catalog-02#section-3.3) describes a Messages API with separate read and write entries. Only write requires a `department` claim. Both require DPoP. Suppose the client's registration says it always uses DPoP and the issuer has approved both entries.

| What the issuer can do for this client and subject | Discovery result |
| --- | --- |
| Release the department claim and allow both operations separately | Two targets, one for read and one for write |
| Allow read but withhold the department claim | One read target |
| Allow neither operation | An empty list |
| Allow both scopes together under a separate approved entry | A combined target is also possible |

The current uniqueness rule gives the server one slot for this audience and resource. Returning `messages.read messages.write` suggests a request that neither individual approval supports. Suppressing one scope hides a legitimate choice. Independent targets solve both problems.

The catalog turns this from an awkward fit into a conflict. Grant Catalog Section 3.3 says: "The Grant Issuer MUST NOT combine permissions from different entries in a single grant." Under -02, a catalog-backed issuer must either advertise merged scopes that it then has to refuse, or hide one of the entries.

## Proposed protocol

### 1. Find the endpoint and send the request

Publish one HTTPS endpoint in authorization server metadata. This proposal uses `token_exchange_targets_endpoint`. Whether to rename the -02 member at all depends on whether -02 is deployed. See "Transition from -02".

```json
{
  "issuer": "https://idp.example/",
  "token_endpoint": "https://idp.example/token",
  "token_exchange_targets_endpoint": "https://idp.example/targets"
}
```

Keep the existing UTF-8 form POST with two required parameters, `subject_token` and `subject_token_type`. Use the same client identity and applicable authentication requirements as the corresponding exchange. For ID-JAG, that means client authentication is required, because ID-JAG Section 4.3.3 requires it at the exchange. The server MAY require stronger authentication for disclosure. An unauthenticated `client_id` MUST NOT unlock client-specific results. This reverses -02, which let the server decide how far to trust an unauthenticated `client_id`.

Validate the token for its declared type, issuer, lifetime, applicable client binding and revocation status. Discovery MUST NOT redeem, rotate or otherwise consume the subject token. If the server cannot safely inspect a credential without consuming it, it MUST reject that type for discovery. Never log credentials. The no-consume rule matters for ID-JAG, which accepts a refresh token as the subject token (ID-JAG Section 4.3). Without it, an IdP that rotates refresh tokens would invalidate the client's token on every discovery call.

The examples abbreviate credentials. Each form body is a single line.

```http
POST /targets HTTP/1.1
Host: idp.example
Authorization: Basic <client-credentials>
Content-Type: application/x-www-form-urlencoded

subject_token=ID_TOKEN&subject_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aid_token
```

### 2. Return independent choices

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "supported_targets": [
    {
      "audience": "https://ras.example/",
      "resource": "https://api.example/messages",
      "requested_token_type": "urn:ietf:params:oauth:token-type:id-jag",
      "scope": "messages.read",
      "display_name": "Read messages"
    },
    {
      "audience": "https://ras.example/",
      "resource": "https://api.example/messages",
      "requested_token_type": "urn:ietf:params:oauth:token-type:id-jag",
      "scope": "messages.write",
      "display_name": "Send messages"
    }
  ]
}
```

The server MUST return a JSON object with a `supported_targets` array. Each element stands alone. Order has no significance. A successful evaluation with no disclosable targets returns `{"supported_targets":[]}`. The server MAY limit the list to useful choices. Clients MUST NOT infer that every unlisted request will fail.

| Member | Presence | Client behavior |
| --- | --- | --- |
| `audience` | Required string | Copy verbatim. Treat it as opaque. |
| `requested_token_type` | Required absolute URI | Copy verbatim. Skip the choice if the client does not support the type. |
| `resource` | Optional. One absolute URI without a fragment, or a non-empty array of them, as in -02. | Send each value as a separate `resource` parameter, unchanged. If absent, omit the parameter. |
| `scope` | Optional space-delimited OAuth scope string | The most the server offers for this target. Request the whole value or any non-empty subset. Never add scopes from another target. If absent, omit the parameter and let the exchange profile govern defaults. |
| `authorization_details_types` | Optional array of type names | Construct any applicable RAR objects under the relevant type definitions. Never copy this array into the exchange. |
| `display_name` | Optional string | Display as untrusted text. Never use it for routing or authorization. |

Omit empty optional members. Ignore unknown members. Skip malformed targets. Reject a response with a missing or malformed `supported_targets` array. If a nonempty array has no usable targets, report that the client cannot use the advertised choices. Only an empty array means the server offered none.

**Proposed specification text**

> Each target describes one combination of Token Exchange request parameters that the authorization server is prepared to evaluate together, with optional metadata. Multiple targets MAY have the same audience and resource. Two targets MUST differ in at least one of `audience`, `requested_token_type`, `resource`, `scope`, or `authorization_details_types`, comparing `resource`, `scope`, and `authorization_details_types` as sets. A client that constructs a request from a target uses that target's `audience`, `requested_token_type`, and `resource` values unchanged, and either its `scope` value or a non-empty subset of it. A client MUST NOT infer that a request combining parameters from different targets is authorized. The authorization server MUST evaluate each exchange independently of any previous discovery response.

The client-side rule is about inference, not about what a client may send. A client can always make any request [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1) allows, and the server cannot tell whether discovery informed it. What discovery must not do is imply that parameters from two targets can be combined.

A target's `scope` is the most the server offers for that combination. A client SHOULD request only the scopes it needs: the whole value or any non-empty subset. This matches the catalog, where one entry can permit "messages.read, messages.write, or both" (Grant Catalog Section 3.1) and "any permitted selection for one input can accompany any permitted selection for another" (Section 3.3). It also preserves -02, whose aggregate scope left the client free to request fewer scopes. If an issuer derives a target from the single entry in Grant Catalog Figure 1, it returns `"scope": "messages.read messages.write"`, and a client that only reads requests `messages.read`.

The server evaluates a subset like any other request and might refuse it, for example when the subset omits a scope that the entry marks as individually required (Grant Catalog Section 3.3). When only some subsets are grantable, the server SHOULD list the useful grantable subsets as their own targets. The server need not enumerate every subset. A client should never request extra permissions merely because they appear in a result.

RAR type names indicate eligibility only. A listed type conveys neither a requirement to use it nor approval for specific values. A client that needs RAR must already understand the applicable profile. If an essential choice cannot be communicated by this model or established through the profile, omit that choice. Do not silently drop a requirement.

**Sender-constrained grants**

Discovery does not describe proof-of-possession requirements, so a target can fail for a binding reason the client cannot see. This happens in both directions. ID-JAG Section 9.11.1.1 makes the DPoP proof at the exchange optional: "the client MAY include a DPoP proof in the request."

- The entry requires DPoP and the client sends no proof. Grant Catalog Section 5.5 has the issuer skip an entry when the request omits an item the entry requires. Both entries in Figure 2 require DPoP.
- The client sends a proof and the entry permits no binding. Grant Catalog Section 6.1.3 says "An entry without grant_binding cannot satisfy that request." The issuer returns `invalid_target`, and "The error does not identify the missing binding."

> The authorization server MUST NOT return a target unless trusted client registration shows that the client's binding behavior satisfies the target's binding requirements. Registration can show this through `dpop_bound_access_tokens` ([RFC 9449 Section 5.2](https://www.rfc-editor.org/rfc/rfc9449.html#section-5.2)) or `tls_client_certificate_bound_access_tokens` ([RFC 8705 Section 3.4](https://www.rfc-editor.org/rfc/rfc8705.html#section-3.4)). A target that requires a binding method is returned only to a client registered to use it. A client registered to always use DPoP is offered only targets that permit DPoP binding.

When `dpop_bound_access_tokens` is `true`, RFC 9449 already requires the server to reject the client's token requests that lack a DPoP header, so the client is known to send a proof. If this rule proves too restrictive, a later revision can add an optional member naming the permitted binding methods.

### 3. Exchange the selected target

For the second target, the client supplies its normal authentication, the same subject token, and the DPoP proof its registration commits it to (ID-JAG Section 9.11.1.1). The proof is specific to the token request.

```http
POST /token HTTP/1.1
Host: idp.example
Authorization: Basic <client-credentials>
DPoP: <proof-for-token-endpoint>
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Atoken-exchange&subject_token=ID_TOKEN&subject_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aid_token&audience=https%3A%2F%2Fras.example%2F&resource=https%3A%2F%2Fapi.example%2Fmessages&requested_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aid-jag&scope=messages.write
```

No discovery handle is sent. The client MUST handle refusal or a narrower grant. Discovery creates no server-side reservation. A direct exchange without discovery continues to work under the same policy.

### 4. Handle errors consistently

Retain the existing error codes and [RFC 6749 Section 5.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.2) response rules. Keep one table in place of repeated error prose.

| Condition | Result |
| --- | --- |
| Missing, repeated or empty required parameter, malformed type URI, or invalid subject token | `invalid_request` |
| Well-formed subject token type unsupported for discovery | `unsupported_token_type` |
| Required client authentication missing or failed | `invalid_client` |
| Valid request with no eligible targets | HTTP 200 with an empty array |
| Server cannot evaluate policy due to a temporary failure | HTTP 503 without sensitive details |

Require `Cache-Control: no-store` on all discovery responses. This reverses -02, which allowed bounded private caching as an opt-in. Results are specific to one subject and client, and subject tokens are short-lived, so a cached result has little reuse. Retain rate limiting, generic error descriptions and limits on disclosure. Keep discovery errors separate from token endpoint errors.

## Tenants and registration

Use the existing exchange inputs to distinguish tenant choices. The issuer must be able to resolve the selected tenant from the actual exchange request and trusted context. A label disappears when the client sends the request.

| Deployment | How to advertise a selectable target |
| --- | --- |
| Separate authorization server issuers | Return each issuer as an audience where the profile permits. |
| Shared issuer, tenant-specific resource URIs | Repeat the audience and vary the resource. |
| Shared issuer and resource, tenant already fixed by trusted context | Return only the applicable tenant's choice. |
| Shared issuer and resource, client must choose a tenant | Use distinct audience aliases if the profile and issuer support them. Otherwise omit ambiguous choices. |

This also corrects -02, which requires a distinct `audience` per tenant in every case. ID-JAG Section 4.3 permits audience aliases, but for tenant-specific resources it keeps the audience fixed: "the audience value remains the Resource Authorization Server identifier and the resource value distinguishes the protected resource."

For ID-JAG, the IdP resolves an alias to the Resource Authorization Server issuer ([ID-JAG Section 4.3](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.3)) and derives `aud_tenant` "from the requested audience and resource and the issuer tenant's configuration" ([Section 6.4](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-6.4)). A display name or an arbitrary tenant string cannot substitute for this mapping.

Remove `tenant` and the downstream `client_id` from the core response. The client still needs to know which registration to use at the Resource Authorization Server. ID-JAG Section 5.1 has the client "authenticate using its registered credential" there for the mapped `client_id`, and Section 6.2 allows client identifiers that are unique only within a tenant.

For ID-JAG, the issued grant can answer this. ID-JAG already expects clients to read the grant: Section 9.11.1.1 has them check its `cnf` claim. The grant's `client_id` and `aud_tenant` claims (Section 3.1) identify the registration to use. ID-JAG states no rule either way on clients relying on those two claims, so confirm the approach with the ID-JAG editors. If they agree, the revised draft should say so explicitly so that removing the hint does not strand clients. A token type that carries no such claims can use an optional extension member if a deployment needs one. Preserve an existing trusted registration mapping. Keep a client that depends on these hints on its current deployment path until that extension or equivalent configuration is available.

## Relationship to the published Grant Catalog

Discovery works with local policy alone, so the draft's section stays informative and short. Proposed draft text:

> An issuer that uses the Grant Catalog derives each target from one approved entry for one resource, and returns the approved scopes as the target's `scope`. The catalog's rules for approval, suspension, expiry, and fallback determine which entries are usable. This specification does not restate them.

The two documents should point at each other. Grant Catalog Section 6.1 says "Catalog retrieval is separate from client discovery," and its Open Questions appendix (Issue 15) asks whether an authenticated client should be able to discover just the grants available to it. This endpoint answers that question for the issuing side.

Implementation notes for a catalog-backed issuer. These stay out of the draft.

1. Start with active approvals in the installed view (Grant Catalog Sections 5.4 and 5.5). Never fall back to manual policy for an activated profile.
2. Filter by the requesting client, subject, tenant, disclosure policy, and any requirements the issuer can already evaluate, including claim release and binding (see "Sender-constrained grants").
3. Construct each choice from one approval for one entry. A single approval may support multiple useful choices. Grant Catalog Section 5.5 step 3 limits a grant to one resource, so a catalog-backed target carries a single `resource` value. Omit internal identifiers, revisions, claim values and approval records.
4. Map the profile to the token type used at issuance. For ID-JAG use `urn:ietf:params:oauth:token-type:id-jag`. The catalog profile URI and the JWT bearer grant type used at redemption serve different purposes.
5. Re-evaluate all requirements at exchange, including the actual proofs and RAR objects. Do not trust a request merely because its parameters appeared in discovery.

This endpoint answers what the issuing server is prepared to issue for this subject and client. [ID-JAG Section 9.7](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-9.7) separately addresses what the receiving server will accept from a given issuer. This proposal leaves that question open.

## Changes from -02

Breaking changes:

- Targets are independent. The `(audience, resource set)` uniqueness rule and scope aggregation are removed. Two targets must still differ in at least one target-defining member.
- `requested_token_type` (required string) replaces `supported_token_types` (optional array). A target that offers two token types becomes two targets. The -02 rule that a token type may be any URI, including the RFC 7523 grant-type URI, carries over.
- `tenant` and `client_id` are removed from the core response.
- A multi-tenant service no longer needs a distinct `audience` per tenant. -02 required one in every case. ID-JAG Section 4.3 varies `resource` instead when resources are tenant-specific.
- The metadata member is renamed, if the conditions in "Transition from -02" apply.

Reversals of deliberate -02 decisions:

- `Cache-Control: no-store` is required. -02 allowed bounded private caching as an opt-in.
- An unauthenticated `client_id` cannot unlock client-specific results. -02 left that trust decision to the server.

Additions:

- Discovery MUST NOT consume the subject token.
- A target is listed only when the client's registered binding behavior satisfies its binding requirements.
- One error table, with HTTP 503 for a temporary policy failure.

Unchanged:

- Request parameters and form encoding.
- `resource` syntax: one value or an array, sent as repeated `resource` parameters.
- Within a target, a client may request fewer scopes than listed.
- `authorization_details_types` and `display_name` semantics.

## Transition from -02

This is a breaking change. An old client may ignore `requested_token_type`, treat the missing `supported_token_types` as unrestricted, or collapse two alternatives into one.

**First decide whether -02 is deployed.** -02 is an individual draft, and IANA has not registered its metadata member. If no deployment needs protecting, keep one metadata member, let the draft revision carry the change, and skip the rest of this section. If you rename anyway, choose the final name now. The coexistence plan below is for implementations, so keep it out of the draft.

If -02 is deployed:

- Advertise the new metadata member only for the revised representation. Update the proposed IANA metadata registration accordingly. Keep `supported_targets` and the existing request syntax.
- During coexistence, keep `token_exchange_target_service_discovery_endpoint` pointing to the -02 URL. Serve the new format at a distinct URL. A legacy response should omit choices it cannot express safely. Never merge disjoint permissions to fit its uniqueness rule.
- New clients use the new endpoint when advertised. They may implement -02 separately. Do not silently reinterpret an old response or retry a denied request against the legacy endpoint.
- If compatibility is essential, retain the old metadata and wire format for an editorial revision, and defer the changed selection semantics together with the field changes. Even then, drop the requirement for a distinct `audience` per tenant, which ID-JAG Section 4.3 does not follow for tenant-specific resources.

## Review checklist

- Two independent choices for the same resource survive parsing and selection.
- A client selecting write sends only `messages.write` and supplies the required proof.
- A client that needs only read access from a `messages.read messages.write` target requests `messages.read`.
- A target with two `resource` values produces two `resource` parameters.
- Withholding the department claim removes write without disclosing the reason.
- A target that requires DPoP is not listed for a client whose registration does not set `dpop_bound_access_tokens`.
- A client registered to always use DPoP is not offered a target whose entry permits no binding.
- No two targets agree on every target-defining member. Two tenants differing only in display text never appear as distinct selectable destinations.
- A valid request with no results is distinguishable from a failed evaluation.
- Discovery leaves the subject token usable, including a refresh token that the IdP rotates on use. Revoking authorization after discovery still prevents issuance.
- If the metadata member is renamed, a legacy client cannot receive the new representation through its configured metadata key.
