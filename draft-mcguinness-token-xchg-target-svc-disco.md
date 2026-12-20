---
title: "OAuth 2.0 Token Exchange Target Service Discovery"
abbrev: "Token Exchange Target Service Discovery"
docName: "draft-mcguinness-token-xchg-target-svc-disco-latest"
category:  "std"
workgroup: "Web Authorization Protocol"
area: "Security"
ipr: "trust200902"
date: 2026-12-20
keyword:
  - "OAuth 2.0"
  - "Token Exchange"
  - "Identity Chaining"
  - "Resource Indicators"
  - "Cross-Domain"
  - "Authorization"
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "mcguinness/draft-mcguinness-token-xchg-target-svc-disco"
  latest: "https://mcguinness.github.io/draft-mcguinness-token-xchg-target-svc-disco/draft-mcguinness-token-xchg-target-svc-disco.html"

author:
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com
 -
    fullname: Aaron Parecki
    organization: Okta
    email: aaron@parecki.com
    uri: https://aaronparecki.com

normative:
  RFC6749:
  RFC7523:
  RFC8259:
  RFC8707:
  RFC8414:
  RFC8693:
  RFC9111:
  RFC9396:

informative:
  RFC6585:
  RFC6755:
  RFC8705:
  RFC9110:
  RFC9449:
  I-D.zehavi-oauth-rar-metadata:
  I-D.ietf-oauth-identity-chaining:
  I-D.mcguinness-oauth-grant-catalog:
    title: OAuth Authorization Grant Catalog
    target: https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-grant-catalog-02
    seriesinfo:
      Internet-Draft: draft-mcguinness-oauth-grant-catalog-02
    author:
      - ins: K. McGuinness
        name: Karl McGuinness
    date: 2026-12-19
  I-D.oauth-identity-assertion-authz-grant:
    title: Identity Assertion JWT Authorization Grant
    target: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06
    seriesinfo:
      Internet-Draft: draft-ietf-oauth-identity-assertion-authz-grant-06
    author:
      - ins: A. Parecki
        name: Aaron Parecki
      - ins: K. McGuinness
        name: Karl McGuinness
      - ins: B. Campbell
        name: Brian Campbell
    date: 2026-10-31

--- abstract

This specification defines an endpoint where an OAuth 2.0 client presents a subject token to discover the Token Exchange Targets it can request through OAuth 2.0 Token Exchange. Each target identifies an audience, a requested token type, and, when applicable, resources, scopes, and eligible authorization details types, and can be requested on its own. The authorization server selects targets for the requesting client and subject and evaluates the actual request when the client performs the token exchange, supporting use cases such as identity chaining and cross-domain delegation.

--- middle

# Introduction

OAuth 2.0 Token Exchange {{RFC8693}} enables a client to present a token issued in one security domain to an authorization server and securely trade it for a new token issued for another domain. The exchanged token is minted with the Target Service's token requirements, including its own audience, resource indicators, and scopes, so it becomes valid and enforceable for the desired downstream service. This enables controlled cross-domain access, removes the confused-deputy problem by ensuring tokens are explicitly targeted to the correct service, and avoids requiring direct trust between the original token issuer and the Target Service.

Authorization Servers may be capable of issuing tokens to multiple services for a given subject token and client, but the client must already know which values it may request. Today, this knowledge is typically provided through static configuration, proprietary APIs, or informal documentation, leading to brittle integrations and unnecessary Token Exchange failures, particularly when subjects are authorized to access only a subset of available services.

This specification defines the OAuth 2.0 Token Exchange Target Service Discovery Endpoint, a standardized mechanism that enables clients to dynamically discover the set of available Token Exchange Targets (such as audiences, resources, scopes, token types, and authorization details types) for a given subject token. The authorization server evaluates both the subject token and the client's permissions and returns only the values the client is authorized to request.

This extension is especially valuable in scenarios requiring identity chaining and cross-domain authorization:

* Progressive token exchange across service boundaries, such as multi-tier microservices architectures and delegated flows where tokens are exchanged with narrower or transformed permissions at each hop. The set of downstream services a client may target, and their required permissions, varies with the subject token's context and the client's authorization, so static configuration cannot anticipate these per-subject and per-client variations and clients attempt exchanges the subject is not authorized to perform.

* Cross-boundary deployments where downstream services exist in separate administrative, organizational, or cloud domains with independently managed authorization policies. Unlike progressive token exchange, which transforms permissions within a single domain, this scenario spans distinct trust boundaries whose policies and authorized targets change dynamically, so a client must discover them at runtime rather than rely on fixed configuration.

* Single Sign-On (SSO) to API flows, such as those enabled by the Identity Assertion JWT Authorization Grant (ID-JAG) {{I-D.oauth-identity-assertion-authz-grant}}, where a client needs to seamlessly connect to cross-domain resources and act on behalf of the user to access APIs.

* Multi-tenant Target Services that share an authorization server, and possibly a resource, across tenants, where the tenant is identified by a claim in the issued token. Discovery lets a client learn which tenants are available to the subject and present a tenant selection to the end user.

This specification provides the following benefits:

* **Dynamic Discovery**: Eliminates static configuration requirements by enabling clients to discover available Token Exchange Targets at runtime, reducing integration failures and improving developer experience.

* **Standardization**: Provides a standardized discovery mechanism, replacing proprietary APIs and improving interoperability across OAuth 2.0 implementations.

* **Real-Time Authorization**: Returns Token Exchange Targets based on real-time policy evaluation, client permissions, and subject token context, ensuring accurate and up-to-date authorization information. This enables per-subject and per-client results, which is essential when the set of available targets varies by user or client.

# Conventions and Definitions {#terminology}

{::boilerplate bcp14-tagged}

This document uses the following terms:

Target Service
: A downstream service that a client accesses using a token obtained through OAuth 2.0 Token Exchange {{RFC8693}}. A Target Service may be multi-tenant (see {{multi-tenant-target-services}}).

Token Exchange Target
: A combination of Token Exchange request parameters (an `audience`, a requested token type, and, where applicable, `resource` and `scope`) that the authorization server has authorized, as a unit, for a given subject token and requesting client. A target may also carry accompanying metadata, including the authorization details types eligible for use with it (`authorization_details_types`) and a display name. Each target is independent of the other targets in the same response (see {{target-selection}}). A Token Exchange Target is returned by the discovery endpoint as an element of the `supported_targets` array; it identifies how a client may obtain a token for a Target Service and does not assert that the service is reachable or operational.

# Token Exchange Target Service Discovery Endpoint

This specification defines a new endpoint for OAuth 2.0 authorization servers that enables clients to discover the set of available Token Exchange Targets (such as audiences, resources, scopes, token types, and authorization details types) for a given subject token when performing OAuth 2.0 Token Exchange {{RFC8693}}.

The endpoint is identified by the authorization server metadata parameter `token_exchange_targets_endpoint`, as defined in {{authorization-server-metadata}}.

## Authorization Server Metadata {#authorization-server-metadata}

This specification defines the following authorization server metadata {{RFC8414}} parameter to enable clients to discover the token exchange target service discovery endpoint:

token_exchange_targets_endpoint
: URL of the token exchange target service discovery endpoint. This URL MUST use the `https` scheme. The authorization server SHOULD publish this metadata value.

The following is a non-normative example of the metadata:

    {
      "issuer": "https://as.example.com",
      "token_exchange_targets_endpoint": "https://as.example.com/target-discovery"
    }

## Endpoint Request

The client makes a request to the token exchange target service discovery endpoint by sending an HTTP POST request to the endpoint URL. The client MUST use TLS as specified in {{Section 1.6 of RFC6749}}.

The endpoint URL MUST be obtained from the authorization server's metadata document {{RFC8414}} using the `token_exchange_targets_endpoint` parameter. The endpoint URL is an absolute URL.

The client sends the parameters using the `application/x-www-form-urlencoded` format per Appendix B of {{RFC6749}}. Character encoding MUST be UTF-8 as specified in Appendix B of {{RFC6749}}. If a parameter is included more than once in the request, the authorization server MUST return an error response with the error code `invalid_request` as described in {{error-response}}.

### Request Parameters {#request-parameters}

The following parameters are used in the request:

subject_token
: REQUIRED. The subject token used as input to discovery. The token type is indicated by the `subject_token_type` parameter.

subject_token_type
: REQUIRED. A string value containing a URI, as described in {{Section 3 of RFC8693}}, that indicates the type of the `subject_token` parameter. This identifier MUST be a valid URI, and SHOULD be registered in the "OAuth URI Registry" as established by {{RFC6755}}.

The client MAY include additional parameters as defined by extensions, and the authorization server MUST ignore parameters it does not understand. The parameters of the client authentication method in use (for example, `client_id`, `client_secret`, or `client_assertion` and `client_assertion_type`) are part of that method and are not treated as unknown parameters.

The authorization server identifies the requesting client in order to evaluate its permissions ({{authorization-policy-enforcement}}). The authorization server MUST require at least the client authentication that it requires for a token exchange request from the same client, and MAY require stronger client authentication for discovery. The means of client authentication are defined by the authorization server and MAY include any method supported by the authorization server, including those defined in {{Section 2.3 of RFC6749}} and extensions. If client authentication is required by the authorization server but is not provided or fails, the authorization server MUST return an error response with the error code `invalid_client` as described in {{error-response}}. A public client that does not authenticate MAY identify itself with the `client_id` parameter, but the authorization server MUST NOT return a target that it would not return without that unauthenticated `client_id` value. The authorization server MAY base its results on the subject token alone when no client identity is established.

### Subject Token Processing {#subject-token-processing}

The authorization server MUST process the `subject_token` parameter according to the following rules:

1. The authorization server MUST validate that the `subject_token` and `subject_token_type` parameters are not empty strings. If either parameter is an empty string, the authorization server MUST return an error response with the error code `invalid_request` as described in {{error-response}}.

2. The authorization server MUST validate that the `subject_token_type` parameter is a valid URI. If the format is invalid (e.g., not a valid absolute URI or URN), the authorization server MUST return an error response with the error code `invalid_request` as described in {{error-response}}.

3. The authorization server MUST determine whether it supports the indicated token type. This determination is an implementation decision and MAY be based on the authorization server's capabilities, the `subject_token` value, the authenticated client, or any combination thereof. If the `subject_token_type` is not supported by the authorization server for the given context, the authorization server MUST return an error response with the error code `unsupported_token_type` as described in {{error-response}}.

4. The authorization server MUST validate the `subject_token` according to the rules for the indicated token type. The validation process MUST verify:
   * The token is properly formatted for the indicated token type
   * The token's signature (if applicable) is valid and can be verified using the appropriate cryptographic keys
   * The token was issued by a trusted issuer
   * The token has not expired
   * The token has not been revoked, where revocation status is applicable and available for the token type; a token known to be revoked MUST be rejected
   * The token is associated with the authenticated client, if client authentication is required

5. If the `subject_token` is invalid for any reason (e.g., malformed, expired, revoked, or does not match the `subject_token_type`), the authorization server MUST return an error response with the error code `invalid_request` as described in {{error-response}}.

6. The authorization server MUST evaluate the `subject_token` in conjunction with the requesting client's permissions (the authenticated client, when client authentication is used) to determine which Token Exchange Targets are available for discovery. The specific authorization policy evaluation mechanism is implementation-specific and MAY be based on scopes, claims, resource-based access control, or other authorization models.

7. The authorization server MUST NOT redeem, rotate, revoke, or otherwise consume the `subject_token` while processing a discovery request, so that the token remains usable for a subsequent token exchange request. For example, an authorization server that rotates refresh tokens on use does not rotate a refresh token presented to this endpoint (some token exchange profiles, such as ID-JAG {{I-D.oauth-identity-assertion-authz-grant}}, accept refresh tokens as subject tokens). If the authorization server cannot validate a subject token of the indicated type without consuming it, it MUST treat that token type as unsupported and return an error response with the error code `unsupported_token_type` as described in {{error-response}}.

### Request Example

The following is an example of a discovery request:

    POST /target-discovery HTTP/1.1
    Host: as.example.com
    Content-Type: application/x-www-form-urlencoded

    client_id=client-A
    &client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
    &client_assertion=eyJhbGciOi...
    &subject_token=SlAV32hkKG...ACCESSTOKEN...
    &subject_token_type=urn:ietf:params:oauth:token-type:access_token


## Endpoint Response

The authorization server validates the request and returns a response with the discovery results. The `Content-Type` header of the response MUST be set to `application/json`.

Because the response contains sensitive, per-subject and per-client authorization information, the authorization server MUST include a `Cache-Control` header field with the `no-store` directive ({{Section 5.2.2.5 of RFC9111}}) in every response from this endpoint, including error responses.

### Successful Response

If the request is valid and authorized, the authorization server returns a JSON {{RFC8259}} object containing a `supported_targets` property: an array of the Token Exchange Targets (see {{terminology}}) available to the client. To perform a token exchange, the client selects one target and uses its values as the corresponding request parameters.

Empty and null values are not valid property values. The authorization server MUST NOT include an optional property whose value would be `null`, an empty string, an empty array, or an array containing an empty string; it MUST omit the property instead. A REQUIRED property MUST have a non-empty value.

Each target object contains the following properties:

audience
: REQUIRED. The value the client uses, verbatim, as the `audience` parameter in a subsequent token exchange request, identifying the Target Service as defined in {{Section 2.1 of RFC8693}}. Its syntax is authorization-server-defined unless constrained by a profile of this specification; the client MUST treat it as opaque and MUST NOT assume it is a URI. If the value is a URI that does not itself provide a usable location (for example, a URN), the authorization server SHOULD also return a `resource` property that provides one. For multi-tenant Target Services, see {{multi-tenant-target-services}}.

requested_token_type
: REQUIRED. The value the client uses, verbatim, as the `requested_token_type` parameter in a subsequent token exchange request, as defined in {{Section 2.1 of RFC8693}}. The value MUST be an absolute URI. A token type identifier MAY be any URI, as permitted by {{Section 3 of RFC8693}}, when that URI identifies the requested token type or token usage profile understood by the authorization server and client. For example, `urn:ietf:params:oauth:grant-type:jwt-bearer` identifies a JWT intended to be presented as a JWT bearer authorization grant as defined by {{RFC7523}}; this specification intentionally permits the RFC 7523 grant-type URI to be used in this role, which the generic `urn:ietf:params:oauth:token-type:jwt` identifier does not convey. Each target has exactly one token type: when the authorization server can issue more than one token type for otherwise identical parameters, it returns one target for each. A client ignores a target whose token type it does not support.

resource
: OPTIONAL. A single resource indicator value or an array of resource indicator values, as defined in {{Section 2 of RFC8707}}, available for this target. Each value MUST be an absolute URI and MUST NOT include a fragment component, per {{Section 2 of RFC8707}}. If present as an array, the array entries correspond to repeated `resource` parameters in the subsequent token exchange request.

scope
: OPTIONAL. A string value containing a space-delimited list of OAuth 2.0 scope values, as defined in {{Section 3.3 of RFC6749}}, that are available for this target. Each scope value MUST conform to the scope syntax defined in {{Section 3.3 of RFC6749}}. If present, the value MUST contain at least one scope value. The value is the largest set of scopes that the authorization server offers together for this target; a client can request a subset of it (see {{target-selection}}). The authorization server determines which scopes to return based on its authorization policy evaluation, which is implementation-specific.

authorization_details_types
: OPTIONAL. An array of strings, each a Rich Authorization Requests (RAR) {{RFC9396}} `authorization_details` type identifier that is eligible for use with this target in a subsequent token exchange. The `authorization_details` request parameter {{RFC9396}} may be used in a token exchange request in addition to, or instead of, `scope`. Each identifier corresponds to an authorization details type supported by the authorization server; this specification does not define those types or their schemas. The schema and examples for a type are obtained from the authorization server's Authorization Details Types Metadata endpoint {{I-D.zehavi-oauth-rar-metadata}}, if published (see {{rich-authorization-requests}}). Listing a type indicates only that the type is available for this target; it does not authorize every schema-valid `authorization_details` object of that type, nor any particular combination of objects. The authorization server evaluates the specific `authorization_details` content (which may include fields such as actions, locations, accounts, or amounts) when the token exchange is performed. The fields permitted or required in an `authorization_details` object are governed by the type definition and its schema per {{RFC9396}}; the target's `resource` and `audience` do not remove or substitute for any field the type requires (for example, `locations`). If omitted, this specification makes no assertion about which authorization details types are available for the target.

display_name
: OPTIONAL. A human-readable name for the target, suitable for display to an end user (for example, in a service picker). This value is intended for presentation only: the client MUST NOT use it as a token exchange parameter or to make routing or authorization decisions, and treats it as untrusted text when displaying it. When several targets share an `audience` and `resource`, the authorization server SHOULD include `display_name` in each of them so that an end user can tell them apart.

Extensions to this specification MAY define additional properties for the response object or for target objects. Clients MUST ignore any properties they do not understand.

Each target is independent, and multiple targets MAY have the same `audience` and `resource`. Two targets in the same `supported_targets` array MUST differ in at least one of `audience`, `requested_token_type`, `resource`, `scope`, or `authorization_details_types`, comparing the values of `resource`, `scope`, and `authorization_details_types` as sets (a single `resource` string is a set of one value). The authorization server MUST NOT return a target whose parameters it would not authorize together in a single token exchange request; in particular, it MUST NOT merge into one target scopes or resources that it authorizes only in separate requests. The order of targets in the array has no significance.

A client MUST ignore a target object that lacks a REQUIRED property or contains an invalid value, and MAY use the remaining targets. A response whose `supported_targets` property is missing or is not an array is invalid.

If no Token Exchange Targets are available for the given subject token and client, the authorization server returns a JSON object with an empty `supported_targets` array: `{"supported_targets": []}`.

The authorization server MAY omit targets, for example to limit disclosure (see {{information-disclosure}}) or to return only the choices that are useful to the client. The absence of a combination of parameters from the response does not mean that a token exchange request for it will fail.

Discovery results reflect authorization at the time of the request and are not a guarantee. The authorization server MUST evaluate each token exchange request on its own, without regard to any earlier discovery response. Discovery creates no reservation or other state that a token exchange request refers to, and a client can make a token exchange request without first calling this endpoint. A token exchange request for a discovered target might still fail (for example, if policy changed, the subject token expired, or the target became unavailable in the interim). A client MUST handle errors from the token exchange request {{RFC8693}} rather than assuming a discovered target will succeed.

### Response Example

The following is an example of a successful discovery response:

    HTTP/1.1 200 OK
    Content-Type: application/json
    Cache-Control: no-store

    {
      "supported_targets": [
        {
          "audience": "https://api.example.com",
          "resource": [
            "https://api.example.com/orders",
            "https://api.example.com/inventory"
          ],
          "requested_token_type":
            "urn:ietf:params:oauth:token-type:access_token",
          "scope": "orders.read inventory.read",
          "authorization_details_types": ["order_management"],
          "display_name": "Read orders and inventory"
        },
        {
          "audience": "https://api.example.com",
          "resource": [
            "https://api.example.com/orders",
            "https://api.example.com/inventory"
          ],
          "requested_token_type":
            "urn:ietf:params:oauth:token-type:access_token",
          "scope": "orders.write",
          "display_name": "Update orders"
        },
        {
          "audience": "https://billing.provider.example",
          "requested_token_type":
            "urn:ietf:params:oauth:grant-type:jwt-bearer",
          "scope": "customer.read customer.write"
        },
        {
          "audience": "https://backend-audit-service.example.com",
          "requested_token_type":
            "urn:ietf:params:oauth:token-type:access_token",
          "scope": "audit.read audit.write"
        }
      ]
    }

The first two targets share an audience and resources and differ only in their scopes. A client that needs to read inventory and update orders makes two token exchange requests, one for each target; the response does not indicate that a single request combining `orders.write` with `inventory.read` would be authorized.

## Using Discovered Targets {#target-selection}

To construct a token exchange request {{RFC8693}} from a discovery response, a client selects one target and sends:

* the target's `audience` value as the `audience` parameter;
* the target's `requested_token_type` value as the `requested_token_type` parameter;
* each of the target's `resource` values, if any, as a `resource` parameter; and
* the target's `scope` value, or a non-empty subset of its scope values, as the `scope` parameter, or no `scope` parameter if the target has none.

The client uses each value unchanged. A client SHOULD request only the scopes it needs. If the target lists `authorization_details_types`, the client can also send an `authorization_details` parameter containing objects of those types (see {{rich-authorization-requests}}).

A response containing two targets indicates that each target can be requested on its own. It does not indicate that a token exchange request combining parameters from both targets will be authorized. A client that needs the access described by two targets makes a token exchange request for each.

The authorization server evaluates a request for a subset of a target's scopes like any other token exchange request and might refuse it, for example when its policy requires a scope that the subset omits. When only some subsets of a target's scopes can be granted, the authorization server SHOULD return the useful grantable subsets as separate targets. The authorization server is not required to list every subset.

## Sender-Constrained Tokens {#sender-constrained-tokens}

A Target Service can require the issued token to be sender-constrained, for example bound to a key using DPoP {{RFC9449}} or to a client certificate using mutual TLS {{RFC8705}}. The client establishes the binding in the token exchange request, for example by including a DPoP proof ({{Section 9.11 of I-D.oauth-identity-assertion-authz-grant}} describes this for ID-JAG). A target does not describe binding requirements, so a token exchange request for a target can fail for a binding reason the client cannot see: when the target requires a binding that the client does not provide, and when the client provides a binding that the target does not permit (see, for example, {{Section 6.1.3 of I-D.mcguinness-oauth-grant-catalog}}).

To avoid returning targets that fail for these reasons, the authorization server uses the client's trusted registration:

* The authorization server MUST NOT return a target that requires a binding method unless the client's registration shows that the client uses that method, for example a client whose `dpop_bound_access_tokens` client metadata ({{Section 5.2 of RFC9449}}) or `tls_client_certificate_bound_access_tokens` client metadata ({{Section 3.4 of RFC8705}}) is `true`.
* If the client's registration shows that the client always uses a binding method, the authorization server MUST NOT return a target that it cannot issue with that binding.

A client whose `dpop_bound_access_tokens` client metadata is `true` sends a DPoP proof in every token request, because the authorization server rejects its token requests that lack one ({{Section 5.2 of RFC9449}}).

## Multi-Tenant Target Services {#multi-tenant-target-services}

A Target Service may be multi-tenant: two or more tenants share the same authorization server, and possibly the same resource. The tenant is identified by a claim in the issued token whose name and encoding are defined by the token format and Target Service (for example, the `aud_tenant` claim of an ID-JAG {{I-D.oauth-identity-assertion-authz-grant}}). The authorization server determines that tenant from the token exchange request and its trusted configuration. A value that the token exchange request does not carry cannot select a tenant, so the targets for different tenants differ in their Token Exchange request parameters.

The authorization server represents the tenants of a multi-tenant Target Service with existing parameters:

| Deployment | Representation of each tenant |
|---|---|
| Each tenant has its own authorization server | A distinct `audience` value |
| Tenants share an authorization server and have tenant-specific resources | The same `audience` value with a distinct `resource` value |
| Tenants share an authorization server and resource, and trusted context already determines the tenant | Only the targets for that tenant |
| Tenants share an authorization server and resource, and the client selects the tenant | A distinct tenant-specific `audience` value, where the authorization server supports one; otherwise, the authorization server omits the targets that it cannot distinguish |
{: title="Representing Tenants with Token Exchange Parameters"}

These representations follow the conventions of ID-JAG, where the `audience` identifies the Resource Authorization Server and, for tenant-specific resources, "the audience value remains the Resource Authorization Server identifier and the resource value distinguishes the protected resource" ({{Section 4.3 of I-D.oauth-identity-assertion-authz-grant}}). An ID-JAG authorization server may also support implementation-specific `audience` values that it resolves to a Resource Authorization Server identifier ({{Section 4.3 of I-D.oauth-identity-assertion-authz-grant}}), and it derives the `aud_tenant` claim from the requested audience and resource and its configuration ({{Section 6.4 of I-D.oauth-identity-assertion-authz-grant}}).

The authorization server SHOULD include the `display_name` property in the targets of a multi-tenant Target Service so that the client can present a tenant choice to an end user.

A multi-tenant Target Service might require a distinct client registration for each tenant, in which case the client needs to know which registration to use when it presents the issued token. This specification does not define a target property for that purpose. When the issued token is an ID-JAG, its `client_id` claim identifies the client at the Resource Authorization Server and its `aud_tenant` claim identifies the tenant ({{Section 3.1 of I-D.oauth-identity-assertion-authz-grant}}); the client can read these claims from the issued ID-JAG, as it does when checking key binding ({{Section 9.11.1.1 of I-D.oauth-identity-assertion-authz-grant}}). Other deployments rely on configuration or on an extension to this specification.

The following is a non-normative example of a discovery response for a multi-tenant Target Service whose Resource Authorization Server governs tenant-specific resources:

    HTTP/1.1 200 OK
    Content-Type: application/json
    Cache-Control: no-store

    {
      "supported_targets": [
        {
          "audience": "https://login.saas.example/",
          "resource": "https://api.saas.example/dev/",
          "requested_token_type":
            "urn:ietf:params:oauth:token-type:id-jag",
          "scope": "orders.read orders.write",
          "display_name": "SaaS Example Dev"
        },
        {
          "audience": "https://login.saas.example/",
          "resource": "https://api.saas.example/staging/",
          "requested_token_type":
            "urn:ietf:params:oauth:token-type:id-jag",
          "scope": "orders.read orders.write",
          "display_name": "SaaS Example Staging"
        }
      ]
    }

The client presents the two tenants to the end user using the `display_name` values (for example, "SaaS Example Dev" and "SaaS Example Staging"). Once the user selects a tenant, the client performs the token exchange with that target's `audience` and `resource` values, from which the authorization server determines the tenant of the issued token.

## Relationship to Rich Authorization Requests {#rich-authorization-requests}

Rich Authorization Requests {{RFC9396}} let a client request fine-grained authorization through the `authorization_details` parameter, in addition to or instead of `scope`. Because a token exchange is a token endpoint request, `authorization_details` may accompany it, and the `authorization_details_types` property lets discovery report which RAR types are eligible for use with a target.

This specification and the Authorization Details Types Metadata defined in {{I-D.zehavi-oauth-rar-metadata}} address complementary layers and do not overlap:

* The Authorization Details Types Metadata endpoint is static and authorization-server-wide: it describes the `authorization_details` types an authorization server supports and their JSON Schemas.
* This discovery endpoint is dynamic and per-subject: for a given subject token and client, it reports which of those types are eligible for a specific target, via the `authorization_details_types` property. Whether a given `authorization_details` object is granted still depends on its contents, which the authorization server evaluates when the token exchange is performed.

A client uses this endpoint to learn which authorization details types it may use for a target, and the Authorization Details Types Metadata endpoint to learn how to construct them. This layering mirrors the relationship between `scopes_supported` and `scope`: the metadata endpoint is the static catalog of what the authorization server supports, while this endpoint reports the subset eligible for a specific target. It is also proactive: reporting the eligible types before the token exchange complements the reactive remediation that {{I-D.zehavi-oauth-rar-metadata}} defines for signaling, after a request fails, what authorization was missing. An authorization server MAY publish both the `token_exchange_targets_endpoint` and the Authorization Details Types Metadata endpoint (`authorization_details_types_metadata_endpoint`) in its metadata {{RFC8414}}.

## Relationship to the Authorization Grant Catalog {#grant-catalog}

This specification does not depend on how the authorization server's policy is configured. One source of that policy is the OAuth Authorization Grant Catalog {{I-D.mcguinness-oauth-grant-catalog}}, in which a Resource Authorization Server publishes the authorization grants it accepts and an administrator of the issuing authorization server approves them. The catalog keeps catalog retrieval separate from client discovery ({{Section 6.1 of I-D.mcguinness-oauth-grant-catalog}}); this endpoint is a client discovery mechanism for the issuing authorization server.

An authorization server that issues grants from a catalog derives each target from one approved entry for one resource, because the catalog does not combine permissions from different entries in a single grant ({{Section 3.3 of I-D.mcguinness-oauth-grant-catalog}}) and selects one resource for each grant ({{Section 5.5 of I-D.mcguinness-oauth-grant-catalog}}). For example, a catalog that publishes separate read and write entries for the same resource yields two targets, one for each entry. For the ID-JAG profile, the target's `requested_token_type` is `urn:ietf:params:oauth:token-type:id-jag` ({{Section 4.3 of I-D.oauth-identity-assertion-authz-grant}}). The catalog's rules for approval, suspension, and expiry ({{Section 5.4 of I-D.mcguinness-oauth-grant-catalog}}) determine which entries can produce targets. Catalog identifiers, revisions, claim requirements, and approval records are not returned in targets.

## Error Response {#error-response}

If the request failed, the authorization server returns an error response as defined in {{Section 5.2 of RFC6749}}. The response MUST use the `application/json` media type, and the `Content-Type` header MUST be set to `application/json`. In addition to the error codes specified in {{Section 5.2 of RFC6749}}, the following error codes may be returned:

unsupported_token_type
: The authorization server does not support the subject token type indicated by the `subject_token_type` parameter.

The HTTP status code is determined as specified in {{Section 5.2 of RFC6749}}. In particular, when the error is `invalid_client` and the client attempted to authenticate via the `Authorization` request header field, the authorization server responds with HTTP 401 (Unauthorized) and includes a `WWW-Authenticate` response header field; otherwise it responds with HTTP 400 (Bad Request).

When the authorization server rate-limits a client (see {{information-disclosure}}), it MAY respond with HTTP 429 (Too Many Requests) {{RFC6585}} and SHOULD include a `Retry-After` header field {{RFC9110}}.

If the authorization server cannot complete its policy evaluation because of a temporary condition, it MUST NOT return a successful response; it responds with HTTP 503 (Service Unavailable) {{RFC9110}} and MAY include a `Retry-After` header field. An empty `supported_targets` array therefore means that the evaluation completed and no targets are available.

The following table summarizes the error conditions of this endpoint:

| Condition | HTTP Status | Error Code |
|---|---|---|
| A required parameter is missing, empty, or repeated, or `subject_token_type` is not a valid URI | 400 | `invalid_request` |
| The subject token is invalid | 400 | `invalid_request` |
| The subject token type is not supported for discovery | 400 | `unsupported_token_type` |
| Required client authentication is missing or failed | 401 or 400 | `invalid_client` |
| The client exceeded a rate limit | 429 | none |
| Policy evaluation could not be completed | 503 | none |
{: title="Discovery Error Conditions"}

### Error Response Example

The following is an example of an error response:

    HTTP/1.1 400 Bad Request
    Content-Type: application/json
    Cache-Control: no-store

    {
      "error": "invalid_request",
      "error_description": "The subject token is invalid or expired"
    }

# Example

This example demonstrates a complete cross-domain identity chaining workflow described in {{I-D.ietf-oauth-identity-chaining}} with the addition of the token exchange target service discovery endpoint.

## Step 1: Discover Target Services

The client begins with a subject access token issued by Domain A and calls the target service discovery endpoint to learn which Token Exchange Targets are available.

### Discovery Request

    POST https://as.domainA.example/target-discovery HTTP/1.1
    Host: as.domainA.example
    Content-Type: application/x-www-form-urlencoded

    client_id=client-A
    &client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
    &client_assertion=eyJhbGciOi...
    &subject_token=SlAV32hkKG...ACCESSTOKEN...
    &subject_token_type=urn:ietf:params:oauth:token-type:access_token

### Discovery Response

    HTTP/1.1 200 OK
    Content-Type: application/json
    Cache-Control: no-store

    {
      "supported_targets": [
        {
          "audience": "https://api.domainB.example",
          "resource": [
            "https://api.domainB.example/orders",
            "https://api.domainB.example/inventory"
          ],
          "requested_token_type":
            "urn:ietf:params:oauth:grant-type:jwt-bearer",
          "scope": "orders.read inventory.read"
        }
      ]
    }

From this response, the client learns that it may request a token exchange for the audience `https://api.domainB.example` with the resources `https://api.domainB.example/orders` and `https://api.domainB.example/inventory` and the scopes `orders.read` and `inventory.read`. The `requested_token_type` value tells the client to request a JWT to be presented to the Target Service as a `jwt-bearer` authorization grant {{RFC7523}}.

## Step 2: Perform Token Exchange

The client now performs a token exchange with Domain A's token endpoint, requesting a JWT for Domain B using the values of the discovered target (see {{target-selection}}).

### Token Exchange Request

    POST https://as.domainA.example/token HTTP/1.1
    Host: as.domainA.example
    Content-Type: application/x-www-form-urlencoded

    grant_type=urn:ietf:params:oauth:grant-type:token-exchange
    &client_id=client-A
    &client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
    &client_assertion=eyJhbGciOi...
    &subject_token=SlAV32hkKG...ACCESSTOKEN...
    &subject_token_type=urn:ietf:params:oauth:token-type:access_token
    &requested_token_type=urn:ietf:params:oauth:grant-type:jwt-bearer
    &audience=https://api.domainB.example
    &resource=https://api.domainB.example/orders
    &resource=https://api.domainB.example/inventory
    &scope=orders.read inventory.read

### Token Exchange Response

    HTTP/1.1 200 OK
    Content-Type: application/json
    Cache-Control: no-store

    {
      "access_token": "eyJraWQiOi...DOMAINB.JWT...",
      "issued_token_type": "urn:ietf:params:oauth:grant-type:jwt-bearer",
      "token_type": "N_A",
      "expires_in": 3600,
      "scope": "orders.read inventory.read"
    }

The client now holds a Domain-B-scoped JWT token that can be used to access the Target Service, derived from Domain A's access token through the token exchange process.

# Security Considerations

## Subject Token Validation

The authorization server MUST validate the subject token as specified in {{subject-token-processing}}. In particular, it MUST verify that the token is well-formed for the indicated type, is correctly signed by a trusted issuer, has not expired, has not been revoked (where revocation status is applicable and available), and, where client authentication is required, is associated with the authenticated client. A token that fails validation MUST be rejected as described in {{subject-token-processing}}.

## Client Authentication

The authorization server SHOULD require client authentication for the discovery endpoint to prevent unauthorized access to authorization information. The authorization server MUST support at least one of the client authentication methods defined in {{Section 2.3 of RFC6749}}. The client authentication required for discovery is at least that required for token exchange, and an unauthenticated `client_id` value cannot add targets to a response (see {{request-parameters}}).

## Authorization Policy Enforcement {#authorization-policy-enforcement}

The authorization server MUST evaluate both the subject token and the client's permissions when determining which Token Exchange Targets to return. The server MUST only return targets that the client is authorized to request in a subsequent token exchange operation. The specific authorization policy evaluation mechanism is implementation-specific and MAY be based on scopes, claims, resource-based access control, attribute-based access control, or other authorization models supported by the authorization server.

## Information Disclosure {#information-disclosure}

The discovery endpoint reveals information about which Target Services are available for a given subject token and client. This information could be used by an attacker to enumerate authorization relationships. To mitigate this risk:

* The authorization server SHOULD require client authentication
* The authorization server SHOULD apply rate limiting to prevent enumeration attacks
* The authorization server MAY return different results based on the authenticated client to limit information disclosure
* The authorization server SHOULD log access to the discovery endpoint for security monitoring

Because each target describes parameters that are authorized together, a response can reveal finer-grained policy than a merged list of scopes would. For example, a read target without a matching write target can reveal that a claim needed for write access is not available for the subject. The authorization server MAY omit targets to limit such disclosure.

## Multi-Tenant Information Disclosure

For multi-tenant Target Services, the `audience`, `resource`, and `display_name` values of targets can reveal the existence of specific tenants. This information could be used by an attacker to enumerate tenants. The authorization server MUST only return target objects that the authenticated client is authorized to discover, applying the same authorization policy enforcement and information disclosure mitigations described in this section.

## Token Confidentiality

The subject token is transmitted in the request. The authorization server MUST require the use of TLS as specified in {{Section 1.6 of RFC6749}} to protect the token in transit. Because the request body carries a live credential, the authorization server MUST NOT record the `subject_token` (or other equally sensitive request content) in logs, audit records, or error reports, and SHOULD avoid emitting it where it could be retained by intermediaries.

## Error Handling

The authorization server MUST NOT provide detailed error messages that could aid an attacker in understanding the authorization server's internal state or policies. Error responses SHOULD be generic and not reveal specific information about why a request failed beyond what is necessary for the client to correct the request.

# Privacy Considerations

The discovery endpoint returns information about authorization relationships between subjects, clients, and Target Services. This information may be considered privacy-sensitive, as it reveals:

* Which Target Services a subject is authorized to access
* The scope of permissions available for each Target Service
* The existence of authorization relationships
* For multi-tenant Target Services, the specific tenants a subject is associated with or authorized to access, as conveyed by the `audience`, `resource`, and `display_name` values of targets

To protect privacy:

* The authorization server SHOULD only return information that the authenticated client is authorized to know
* The authorization server SHOULD apply the principle of least privilege when determining which Token Exchange Targets to return
* The authorization server SHOULD only return targets for the tenants that both the subject and the authenticated client are authorized to access
* The authorization server SHOULD log access to the discovery endpoint in accordance with applicable privacy regulations
* The authorization server MAY provide mechanisms for subjects to control or limit the information returned by the discovery endpoint

# IANA Considerations

## OAuth Authorization Server Metadata Registry

This specification registers the following value in the IANA "OAuth Authorization Server Metadata" registry established by {{RFC8414}}.

Metadata Name: `token_exchange_targets_endpoint`

Metadata Description: URL of the token exchange target service discovery endpoint

Change Controller: IETF

Specification Document(s): \[\[ This document \]\]

## OAuth Extensions Error Registry

This specification registers the following error in the IANA "OAuth Extensions Error Registry" established by {{RFC6749}}, adding a usage location for the token exchange target service discovery endpoint. The error name `unsupported_token_type` is also registered for other usage locations (for example, the token revocation endpoint); this registration adds a distinct usage location and does not change the existing entries.

Error Name: `unsupported_token_type`

Error Usage Location: Token exchange target service discovery endpoint response

Related Protocol Extension: OAuth 2.0 Token Exchange Target Service Discovery

Change Controller: IETF

Specification Document(s): \[\[ This document \]\]

--- back

# Acknowledgments
{:numbered="false"}

The authors would like to thank the following individuals who contributed ideas, feedback, and wording that helped shape this specification: Max Gerber

# Document History
{:numbered="false"}

-03

* Added optional discovery of Rich Authorization Requests (RFC 9396) authorization details: the optional `authorization_details_types` target property, which lists the authorization details types eligible for a target (listing a type does not authorize a specific `authorization_details` object), and a Relationship to Rich Authorization Requests section that aligns this endpoint (dynamic, per-subject) with the Authorization Details Types Metadata endpoint (static, authorization-server-wide) of draft-zehavi-oauth-rar-metadata. RFC 9396 is referenced normatively.
* Made Token Exchange Targets independent: removed the rule that the `(audience, resource set)` pair is unique and that `scope` aggregates the scopes authorized for it. Targets may share an audience and resource but must differ in a target-defining property, and must not merge permissions that are authorized only separately. Added a Using Discovered Targets section: the client uses one target's values, may request a subset of its scopes, and cannot infer that parameters of different targets can be combined.
* Replaced the optional `supported_token_types` array with the REQUIRED `requested_token_type` string; a target that offers several token types becomes several targets.
* Removed the `tenant` and `client_id` properties. Multi-tenant Target Services are represented with `audience` and `resource` values, aligned with Section 4.3 of ID-JAG, instead of always requiring a distinct `audience` per tenant.
* Added a Sender-Constrained Tokens section: a target is returned only when the client's registered binding behavior fits the target's binding requirements.
* Required at least the client authentication that applies to token exchange; an unauthenticated `client_id` can no longer add targets to a response.
* Required that discovery not consume the subject token.
* Required `Cache-Control: no-store` on every response, removing the private caching option; added HTTP 503 for incomplete policy evaluation and a table of error conditions.
* Added an informative Relationship to the Authorization Grant Catalog section.
* Renamed the metadata parameter to `token_exchange_targets_endpoint`.
* Pinned the ID-JAG reference to draft -06; added informative references to RFC 8705, RFC 9449, and the Authorization Grant Catalog.

-02

* Added optional support for multi-tenant Target Services that share an authorization server and/or resource across tenants, via the optional `tenant`, `display_name`, and `client_id` properties and a new Multi-Tenant Target Services section; a distinct `audience` per tenant selects the tenant without changing the OAuth 2.0 Token Exchange request contract.
* Added a terminology section defining "Target Service" (the downstream service) and "Token Exchange Target" (a pre-authorized combination of Token Exchange request parameters); named each response element a "target object"; and clarified that discovery returns authorized Token Exchange Targets, not an assertion that a service is reachable.
* Defined the `audience` property as the exact, opaque value the client uses verbatim in Token Exchange, with authorization-server-defined syntax unless profiled, and specified that the `(audience, resource set)` pair uniquely identifies a target whose `scope` is the aggregate authorized for that pair.
* Clarified requesting a JWT for use as an RFC 7523 `jwt-bearer` authorization grant: examples and `supported_token_types` use `urn:ietf:params:oauth:grant-type:jwt-bearer` as the token type value (replacing the invalid `urn:ietf:params:oauth:token-type:jwt-bearer`), a token type identifier must identify the requested token type or usage, and RFC 7523 is now normative.
* Aligned the `resource` property with RFC 8707 (absolute URI, no fragment, array entries mapping to repeated `resource` parameters).
* Consolidated empty-value handling into a single rule: optional properties with an empty string, empty array, or null value are omitted, and a present `scope` contains at least one value.
* Clarified the client identity model (client authentication parameters are not unknown parameters; public-client identification) and that the requesting client's permissions are evaluated.
* Switched the caching reference to RFC 9111 (normative): no-store by default, with bounded private caching as an opt-in and no shared-cache storage.
* Defined error behavior: registered an `unsupported_token_type` usage location in the OAuth Extensions Error Registry, mapped `invalid_client` to HTTP 401 per RFC 6749, and added HTTP 429 with `Retry-After` (RFC 6585, RFC 9110) for rate limiting.
* Strengthened security and privacy guidance: the subject token must not be logged, the subject-token revocation check applies where revocation status is available, and multi-tenant tenant/client information is disclosed only to authorized clients.
* Moved the Authorization Server Metadata parameter into the endpoint section so the endpoint URL is discovered before it is used.
* Editorial: replaced the obsolete RFC 7159 reference with RFC 8259, corrected the `abbrev` value, set IANA change controllers to IETF, added client authentication to the examples, narrowed the abstract, and made terminology and capitalization consistent.

-01

* Changed discovery response to an object for extensibility with supported_targets param
* Updated references

-00

* Initial revision

