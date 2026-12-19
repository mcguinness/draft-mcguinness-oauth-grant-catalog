---
title: "OAuth Authorization Grant Catalog"
abbrev: "OAuth Grant Catalog"
category: std

docname: draft-mcguinness-oauth-grant-catalog-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - OAuth
 - authorization grant
 - JWT authorization grant
 - cross-domain
 - metadata
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "mcguinness/draft-mcguinness-oauth-grant-catalog"
  latest: "https://mcguinness.github.io/draft-mcguinness-oauth-grant-catalog/draft-mcguinness-oauth-grant-catalog.html"

author:
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com

normative:
  ID-JAG: I-D.draft-ietf-oauth-identity-assertion-authz-grant-06
  WAG: I-D.carleton-workload-authz-grant-02
  JWT-DPOP: I-D.draft-parecki-oauth-jwt-dpop-grant-02
  RFC3986:
  RFC6749:
  RFC6750:
  RFC7493:
  RFC7515:
  RFC7519:
  RFC7521:
  RFC7523:
  RFC7800:
  RFC8259:
  RFC8414:
  RFC8693:
  RFC8705:
  RFC8707:
  RFC8725:
  RFC9110:
  RFC9111:
  RFC9396:
  RFC9449:
  RFC9493:
  RFC9700:
  RFC9728:
  RFC10070:
  OpenID.Enterprise:
    title: "OpenID Connect Enterprise Extensions 1.0 - draft 01"
    target: https://openid.net/specs/openid-connect-enterprise-extensions-1_0-01.html
    author:
      -
        ins: D. Hardt
        name: Dick Hardt
      -
        ins: K. McGuinness
        name: Karl McGuinness
    date: 2025-09

informative:
  RFC6838:
  RFC6839:

--- abstract

An OAuth Authorization Grant Catalog describes the JWT authorization
grants an authorization server accepts from a trusted issuer for
each tenant and protected resource. This specification defines how
the issuer retrieves the catalog using OAuth and issues grants
under locally approved entries, and what the authorization server
checks when a client redeems such a grant. It defines mappings for
Identity Assertion JWT Authorization Grants and Workload
Authorization Grants and describes how to define other mappings.

--- middle

# Introduction {#introduction}

An authorization server can accept JWT authorization grants
{{RFC7523}} issued by another party. To issue a grant, the issuer
needs to know which target tenants, protected resources, scopes,
authorization details, claims, subject identifier formats, and
grant binding methods the server accepts.

An administrator at the issuer typically copies these values from
documentation, and a mistake or later change surfaces only when the
authorization server rejects a grant. These requirements can vary
by issuer, tenant, and grant profile. OAuth Authorization Server
Metadata {{RFC8414}} and Protected Resource Metadata {{RFC9728}}
describe public capabilities. Publishing relationship-specific
requirements in this metadata could disclose trust relationships
({{Section 9.7 of ID-JAG}}).

This specification defines an OAuth Authorization Grant Catalog.
Each trusted issuer retrieves, over OAuth, a view of the catalogs
the authorization server offers it. The view identifies the eligible
target tenants, and each tenant's catalog describes the grants the
server accepts from that issuer. Each entry describes one way to
issue a grant for one protected resource under one grant profile.

An administrator at the issuer decides which entries, or which parts
of an entry, to approve for each target tenant. For example, the
server might accept grants for both read and write access to a
Messages API. The administrator can approve read access alone.
Neither publishing nor approving an entry authorizes a client to
obtain a grant or obliges the server to redeem one.

The issuer activates catalog-based issuance separately for each
profile, replacing any manual configuration for that profile.
Once a profile is activated, every grant for that profile
and relationship requires an approved entry. The issuer refreshes
the view to detect changes. If the view reaches its locally
configured maximum age, issuance for activated profiles stops until
a refresh succeeds. A withdrawn entry therefore stays in use no
longer than that age, even if the issuer cannot reach the server.

This specification defines mappings for Identity Assertion JWT
Authorization Grants (ID-JAGs) {{ID-JAG}} and Workload Authorization
Grants (WAGs) {{WAG}}. A mapping defines how an approved entry becomes
claims in a grant and what the authorization server checks when a
client redeems the grant. Other JWT authorization grant profiles can
define additional mappings.

Establishing trust, registering clients, and mapping client and
subject identifiers between servers are outside the scope of this
specification.

The rest of this document calls the issuer the Grant Issuer and the
authorization server the Resource Authorization Server.

# Conventions and Terminology {#conventions}

{::boilerplate bcp14-tagged}

This document uses the terminology of {{RFC6749}} and {{RFC7523}}.

JWT authorization grant (JAG)
: A JSON Web Token (JWT) {{RFC7519}} presented as an authorization
  grant under {{Section 2.1 of RFC7523}} or a profile such as
  {{JWT-DPOP}}.

Grant profile
: Rules for interpreting, issuing, and redeeming a grant.

Grant Issuer
: The issuer that signs the grant. It acts as an OAuth client
  when retrieving the catalog.

Resource Authorization Server
: The authorization server that publishes the catalog and at which
  the client redeems the grant for an access token.

Tenant
: An administrative boundary within an issuer. The *issuer tenant*
  belongs to the Grant Issuer and the *target tenant* to the Resource
  Authorization Server. Tenant identifiers are strings unique within
  an issuer. An issuer MUST NOT reassign them to other tenants.

Relationship
: An association between a Grant Issuer and one Resource Authorization
  Server. Its key consists of both issuer identifiers and, for a
  multi-tenant Grant Issuer, the issuer tenant identifier.

Relationship View
: All catalog information the Resource Authorization Server offers
  a relationship at a given time.

# Catalog Data Model {#data-model}

Each eligible target tenant references one catalog in the
Relationship View. Several tenants can share a catalog.

In the Messages API example, an enterprise uses a messaging
application and wants an assistant to read messages on behalf of
its employees. The enterprise's identity provider (IdP) issues an
ID-JAG to the assistant. The assistant redeems the grant at the
application's authorization server for an access token to call the
API.

## Relationship View {#relationship-view}

The view is a single JSON object {{RFC8259}} and MUST conform to
I-JSON {{RFC7493}}. Implementations MUST compare identifiers and
protocol values as strings without normalization
({{Section 6.2.1 of RFC3986}}). JSON `null` is invalid for every
member defined in this document, even when the member is optional
({{validation}}).

The following four members are REQUIRED.

`authorization_server`
: The Resource Authorization Server's issuer identifier {{RFC8414}},
  expressed as a string.

`grant_issuer`
: An object whose required `issuer` string contains the issuer
  identifier of the Grant Issuer. The `tenant` member identifies
  the issuer tenant and MUST be present if and only if the Grant
  Issuer is multi-tenant. The Resource Authorization Server derives
  both values from the authenticated relationship.

`tenants`
: An array of objects, one per eligible target tenant. Each object
  contains a required `grant_catalog` string that identifies a catalog in
  `grant_catalogs`. The Resource Authorization Server MUST include
  the target tenant identifier in `tenant_id` if and only if the
  server's issuer identifier alone does not identify the tenant.
  Each `tenant_id` MUST be unique. An object without `tenant_id`
  MUST be the only object in the array.

`grant_catalogs`
: An array containing each referenced catalog exactly once and no
  others. Each catalog has an `id` and an `entries` array of objects
  ({{entry}}). An empty `entries` array offers no grants.

Both arrays are empty if no target tenants are eligible.

Catalog and entry identifiers (`id`) are stable, non-empty strings
of at most 255 UTF-8 octets. Catalog identifiers are unique within
a view. Entry identifiers are unique within a catalog. Tenant,
catalog, and entry objects can include `display` and `description`
strings for administrators. These strings do not affect issuance.

In {{fig-view}}, the enterprise is `org-acme` at the IdP and
`customer-acme` at the application. The entry permits
`messages.read`, `messages.write`, or both. The entry requires grant
binding using Demonstrating Proof of Possession (DPoP) {{RFC9449}}.

~~~ json
{
  "authorization_server": "https://ras.example/",
  "grant_issuer": {
    "issuer": "https://idp.example/",
    "tenant": "org-acme"
  },
  "tenants": [
    {
      "tenant_id": "customer-acme",
      "grant_catalog": "standard"
    }
  ],
  "grant_catalogs": [
    {
      "id": "standard",
      "entries": [
        {
          "id": "messages",
          "revision": "1",
          "profile": "urn:ietf:params:oauth:grant-profile:id-jag",
          "resource": "https://api.example/messages",
          "scope": {
            "requirement": "required",
            "values": [
              {"scope": "messages.read"},
              {"scope": "messages.write"}
            ]
          },
          "grant_binding": {
            "requirement": "required",
            "methods": ["dpop"]
          }
        }
      ]
    }
  ]
}
~~~
{: #fig-view title="Relationship View for the Messages API"}

## Catalog Entry {#entry}

An entry describes one way to issue a grant for one resource under
one profile. The following four members are REQUIRED.

`id`
: The entry identifier ({{relationship-view}}).

`revision`
: An opaque string of at most 255 UTF-8 octets identifying the
  version of the entry ({{revision}}).

`profile`
: A URI string identifying the grant profile ({{profiles}}). This
  is the identifier used in `authorization_grant_profiles_supported`
  ({{Section 7.2 of ID-JAG}}). Several profiles can use the same
  OAuth grant type.

`resource`
: An absolute URI string without a fragment {{RFC8707}}. If the
  resource publishes Protected Resource Metadata {{RFC9728}}, the
  Resource Authorization Server MUST use the exact `resource` value
  from that metadata. All scopes and authorization details in the
  grant apply to this resource.

The remaining members are optional. If an entry omits a member,
the Grant Issuer MUST omit the corresponding input from the grant.
For example, {{fig-view}} omits `claims`, so the grant cannot include
`email`. The profile defines which claims are reserved ({{profiles}}).

`scope`
: An object with `requirement` and a `values` array. Each element
  is an object whose `scope` member contains a single scope token
  ({{Section 3.3 of RFC6749}}).

`authorization_details`
: An object with `requirement` and a `types` array. Each element
  is an object whose `type` member names an authorization details
  type {{RFC9396}}. The entry constrains only the types. A grant
  can contain multiple objects of the same type.

`claims`
: An array of objects, each with a `claim` member naming a
  non-reserved claim. The entry controls which claims the grant
  can include. Local policy controls their values.

`sub_id`
: An object with `requirement` and a `formats` array of names from
  the "Security Event Identifier Formats" registry {{RFC9493}}.
  The grant can carry one additional subject identifier.

`grant_binding`
: An object with `requirement` and a `methods` array of binding
  method names. This specification defines `dpop` for a DPoP key
  {{RFC9449}} and `mtls` for an X.509 certificate {{RFC8705}}.
  A bound grant uses exactly one method. Client authentication
  and access token binding are independent of grant binding.

Each input object MUST contain its specified array. Each of the
five arrays, when present, MUST be non-empty. The scope tokens,
type names, claim names, format names, and method names MUST be
unique strings within their respective arrays.

Scope, type, and claim objects can include `display` and `description`
strings. A type object can include `documentation_uri` and a claim
object can include `definition_uri`. Both are absolute HTTPS URI
strings for human reference.

## Required and Optional Inputs {#requirement}

The `scope`, `authorization_details`, `sub_id`, and `grant_binding`
objects MUST each contain a `requirement` string with one of two
values.

`required`
: The grant MUST include at least one listed item.

`optional`
: The grant can omit the entire input.

Every item in the grant MUST be listed. Individual scope, type, and
claim objects can also specify `requirement`, which defaults to
`optional`. The grant MUST include each `required` item. For a
required type, it includes at least one authorization details object
of that type. An optional input MUST NOT contain a required item.
Claims have only individual requirements.

In {{fig-view}}, a scope is required but neither token is individually
required. Setting `"requirement": "required"` on `messages.read`
would require that scope even when the grant includes `messages.write`.

Within one entry, any permitted selection for one input can accompany
any permitted selection for another. The Grant Issuer MUST NOT
combine permissions from different entries in a single grant.

When one input depends on another, the Resource Authorization Server
publishes separate entries. For example, suppose the Messages API
accepts either read or write access per grant and requires a
`department` claim only for write access. The following array
replaces the `entries` array in {{fig-view}}.

~~~ json
[
  {
    "id": "read",
    "revision": "1",
    "profile": "urn:ietf:params:oauth:grant-profile:id-jag",
    "resource": "https://api.example/messages",
    "scope": {
      "requirement": "required",
      "values": [{"scope": "messages.read"}]
    },
    "grant_binding": {"requirement": "required", "methods": ["dpop"]}
  },
  {
    "id": "write",
    "revision": "1",
    "profile": "urn:ietf:params:oauth:grant-profile:id-jag",
    "resource": "https://api.example/messages",
    "scope": {
      "requirement": "required",
      "values": [{"scope": "messages.write"}]
    },
    "claims": [{"claim": "department", "requirement": "required"}],
    "grant_binding": {"requirement": "required", "methods": ["dpop"]}
  }
]
~~~
{: #fig-alternatives title="Alternative Entries for the Messages API"}

## Entry Revision {#revision}

An entry's rules consist of its profile, resource, permitted inputs,
and requirements. For a given relationship, catalog `id`, and entry
`id`, the Resource Authorization Server MUST change `revision` when
the rules change. It MUST NOT reuse a revision for different rules.

Array order, explicit default values, presentation strings, and
documentation links do not affect the rules. The Grant Issuer
compares only the members it understands.

A revision identifies the rules for one entry. An HTTP entity tag
applies to the entire view ({{refresh}}).

# Retrieving a Catalog {#oauth-binding}

To retrieve or refresh a Relationship View, the Grant Issuer signs
a JWT on its own behalf and exchanges it for a catalog access token.
The client that redeems the JAG does not participate.

~~~ ascii-art
Grant Issuer                         Resource Authorization Server
     |                                              |
     |  POST to token endpoint                      |
     |  Catalog access assertion, resource, scope   |
     |--------------------------------------------->|
     |                         Catalog access token |
     |<---------------------------------------------|
     |                                              |
     |  GET from catalog endpoint with access token |
     |--------------------------------------------->|
     |                            Relationship View |
     |<---------------------------------------------|
~~~
{: title="Catalog Retrieval"}

## Prerequisites and Discovery {#as-metadata}

The servers MUST agree outside this protocol on the relationship,
the grant profiles the catalog governs, and the eligible target
tenants. They also agree on signing key sources and algorithms, and
on when the Resource Authorization Server begins enforcing each
profile's redemption rules ({{issuing}} and {{profiles}}). For
catalog access, they MUST agree to require client authentication,
a DPoP-bound catalog access assertion, or both ({{sec-cross-jwt}}).

For a multi-tenant Grant Issuer, the servers identify the issuer
tenant during retrieval by the stable, issuer-specific `tenant` value
defined in Section 2.2 of {{OpenID.Enterprise}}. The account
categories `personal` and `organization` cannot identify a tenant.
Each grant profile specifies how to identify the same tenant in a
grant.

The Resource Authorization Server MUST publish the following member
in its Authorization Server Metadata {{RFC8414}}.

`authorization_grant_catalog_endpoint`
: The HTTPS URL of the catalog endpoint, expressed as a string
  without a fragment. This URL also serves as the resource indicator
  {{RFC8707}} for the catalog access token.

Before using `token_endpoint` or `authorization_grant_catalog_endpoint`,
the Grant Issuer MUST validate the metadata against the configured
issuer identifier of the Resource Authorization Server
({{Section 3.3 of RFC8414}}). It MUST NOT use this protocol if
either endpoint is missing.

## Catalog Access Assertion {#assertion}

The Grant Issuer signs the catalog access assertion, a JWT {{RFC7519}},
using JSON Web Signature (JWS) {{RFC7515}}. The JWS Protected Header
MUST contain `typ` set to `oauth-grant-catalog-access+jwt` and `alg`
set to an asymmetric signature algorithm. The `kid` header parameter
is optional.

The following claims are REQUIRED except where indicated.

`iss` and `sub`
: Both contain the issuer identifier of the Grant Issuer.

`aud`
: The issuer identifier of the Resource Authorization Server as a
  single JSON string.

`tenant`
: The issuer tenant identifier. A multi-tenant Grant Issuer MUST
  include this claim. Other Grant Issuers MUST omit it.

`iat` and `exp`
: The issuance and expiration times. The assertion MUST expire
  within 300 seconds of issuance.

`jti`
: A unique identifier for the assertion.

`cnf`
: Present only for a DPoP-bound assertion. Its sole member, `jkt`,
  contains the thumbprint of the Grant Issuer's DPoP key
  ({{Section 3 of JWT-DPOP}}).

The assertion MUST NOT include `aud_tenant` or identify a target
tenant, application client, end user, or workload. Because the
`tenant` claim is signed, a multi-tenant Grant Issuer can use one
client registration across its issuer tenants at a Resource
Authorization Server.

The following example shows the claims for the relationship in
{{fig-view}}.

~~~ json
{
  "iss": "https://idp.example/",
  "sub": "https://idp.example/",
  "aud": "https://ras.example/",
  "tenant": "org-acme",
  "iat": 1788897600,
  "exp": 1788897720,
  "jti": "catalog-request-123"
}
~~~

## Token Request {#token-request}

The Grant Issuer presents the assertion as an authorization grant
at the token endpoint ({{Section 2.1 of RFC7523}}). The request
MUST include the following parameters.

`grant_type`
: `urn:ietf:params:oauth:grant-type:jwt-bearer` for an unbound
  assertion or `urn:ietf:params:oauth:grant-type:jwt-dpop` for a
  DPoP-bound assertion ({{Section 4.1 of JWT-DPOP}}).

`assertion`
: The signed catalog access assertion.

`resource`
: The exact value of `authorization_grant_catalog_endpoint`.

`scope`
: The single scope value `authorization_grant_catalog.read`.

The Grant Issuer MUST use the protections agreed in {{as-metadata}}.
When client authentication is required, it uses its registered
method. A JWT used for client authentication MUST have the Resource
Authorization Server's issuer identifier as its sole audience
{{RFC10070}}. Without client authentication, the Grant Issuer MUST
use a DPoP-bound assertion and omit `client_id`.

For a DPoP-bound assertion, the Grant Issuer MUST verify that
`grant_types_supported` lists the DPoP grant type and include the
proof defined in {{JWT-DPOP}}. A Resource Authorization Server that
advertises both this grant type and the catalog endpoint MUST
support DPoP-bound catalog access assertions.

The following request uses client authentication and an unbound
assertion. The example abbreviates the assertion and adds line
breaks to the request body for readability.

~~~ http-message
POST /oauth2/token HTTP/1.1
Host: ras.example
Authorization: Basic Y2F0YWxvZy1jbGllbnQ6ZXhhbXBsZQ==
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer
&assertion=eyJ0eXAiOiJvYXV0aC1ncmFudC1jYXRhbG9nLWFjY2Vzcytqd3Qi...
&resource=https%3A%2F%2Fras.example%2Foauth2%2Fgrant-catalog
&scope=authorization_grant_catalog.read
~~~

## Token Issuance {#token-response}

Before issuing a catalog access token, the Resource Authorization
Server MUST successfully complete the following checks.

1. Verify the requested resource and scope. For the DPoP grant type,
   validate the proof as specified in {{Section 5 of JWT-DPOP}}.

2. Validate the assertion ({{Section 3 of RFC7523}} and {{assertion}}).
   Check the protected `typ` and verify the signature using an
   algorithm allowed for the configured issuer {{RFC8725}}. Use a
   key from the Grant Issuer's `jwks_uri` {{RFC8414}} or a key
   provisioned for the relationship. Reject expired or future-dated
   assertions, allowing for clock skew. Reject any assertion whose
   `exp` exceeds `iat` by more than 300 seconds, regardless of skew.

3. Verify that `iss` and the presence and value of `tenant` identify
   a currently authorized relationship. If client authentication
   is required or attempted, authenticate the client and verify
   that the relationship authorizes it to act for the issuer.

4. For the DPoP grant type, verify that `cnf.jkt` matches the
   thumbprint of the proof key. For the bearer grant type, reject
   the request if the assertion contains `cnf`, the relationship
   requires binding, or the client is unauthenticated.

5. Atomically check and record the first accepted use of `jti` for
   this `iss` across all token endpoint instances. Reject replays.
   Retain the record until the assertion expires plus the allowed
   clock skew. Failed requests, including DPoP nonce challenges,
   do not consume `jti`.

On success, the server returns a token response
({{Section 5.1 of RFC6749}}). It MUST associate the token with the
authenticated relationship and restrict it to the catalog endpoint
and the `authorization_grant_catalog.read` scope. It SHOULD limit
the token lifetime to a few minutes and MUST NOT issue a refresh
token. For a DPoP-bound assertion, it MUST bind the token to the
same key and return `DPoP` as the `token_type`. This excludes the
bearer token that {{Section 6 of JWT-DPOP}} permits.

The server MUST NOT issue a token for this resource or scope except
in response to a request under {{token-request}}. It MUST NOT accept
a catalog access assertion for client authentication or as a grant
for any other resource or scope.

## Catalog Request and Response {#view-document}

The Grant Issuer sends an HTTP GET request to the catalog endpoint
with the access token in the `Authorization` header field {{RFC6750}}.
For a DPoP-bound token, it uses the `DPoP` authentication scheme
and includes a proof ({{Section 7 of RFC9449}}). It MUST send the
token only to the exact URL obtained in {{as-metadata}} and
MUST NOT follow redirects.

~~~ http-message
GET /oauth2/grant-catalog HTTP/1.1
Host: ras.example
Authorization: Bearer 2YotnFZFEjr1zCsicMWpAA
Accept: application/oauth-grant-catalog+json
~~~

For every request, including conditional requests, the Resource
Authorization Server MUST validate the token, its resource, scope,
and any sender binding, and verify that the relationship is still
authorized. It MUST select the view solely from the relationship
associated with the token.

An HTTP 200 (OK) response contains the complete Relationship View
({{fig-view}}) with media type `application/oauth-grant-catalog+json`.
The view MUST reflect one consistent state of the relationship.
The server MUST include `Cache-Control: no-store` {{RFC9111}}.
The Grant Issuer stores the view as application configuration
separately for each relationship.

## Refresh {#refresh}

The Grant Issuer MUST NOT have more than one retrieval in progress
for the same relationship. The server SHOULD provide a strong
entity tag and support `If-None-Match` {{RFC9110}}. In a conditional
request, the Grant Issuer MUST use only the tag of the view currently
staged or installed for that endpoint and relationship. An HTTP 304
(Not Modified) response confirms the view identified by that tag
only if the Grant Issuer obtains current metadata ({{composition}}).

This protocol is designed for views with up to several thousand
tenant objects. To reduce transfer size, the Grant Issuer SHOULD
advertise supported content codings in `Accept-Encoding` {{RFC9110}}.
The server SHOULD compress the view when the Grant Issuer accepts a
coding the server supports. Size limits apply after decompression
({{sec-external}}).

## Errors {#errors}

The token endpoint returns errors as specified in
{{Section 5.2 of RFC6749}} and, for DPoP, {{Section 5 of JWT-DPOP}}.
The following error codes apply to catalog access.

`invalid_target`
: The `resource` parameter is missing or incorrect {{RFC8707}}.

`invalid_scope`
: The `scope` parameter is missing or incorrect.

`invalid_grant`
: The assertion is invalid or replayed, the relationship is
  unauthorized, the authenticated client does not match the issuer,
  or the assertion fails the binding requirement.

The catalog endpoint returns errors as specified in
{{Section 3 of RFC6750}} and {{RFC9449}}. An HTTP 401 response with
`invalid_token` can indicate an expired token. The Grant Issuer
treats it as a failed retrieval ({{activation}}).

Error responses MUST NOT reveal whether other issuers, tenants,
catalogs, or entries exist.

# Using a Catalog {#processing}

## Validating a View {#validation}

The Grant Issuer first validates the response as a whole. It MUST
reject the view if any of the following checks fails.

1. The media type is `application/oauth-grant-catalog+json`, ignoring
   parameters. The entire document conforms to I-JSON {{RFC7493}}.
   Duplicate member names anywhere, even within an entry, invalidate
   the document.

2. The `authorization_server` member matches the configured issuer
   identifier of the Resource Authorization Server. The `grant_issuer`
   member matches the issuer and issuer tenant for which the Grant
   Issuer requested the view, including the absence of `tenant` where
   applicable.

3. The document outside its entries conforms to {{relationship-view}}.
   Each entry is an object with a valid `id` unique within its catalog.

The Grant Issuer then validates individual entries against
{{relationship-view}}, {{entry}}, {{requirement}}, and the grant
profile. A malformed entry (for example, one with a numeric `display`)
or an unsupported profile makes only that entry unusable. The
Grant Issuer MUST skip it for issuance.

For each well-formed entry, the Grant Issuer checks for an active
or suspended approval with the same relationship, catalog `id`,
entry `id`, and `revision`. If the rules differ from those recorded
with that approval, it MUST reject the entire view ({{revision}}).

The Grant Issuer SHOULD tell administrators why it rejected a view
or cannot use an entry.

The Grant Issuer MUST ignore unknown JSON members. An extension
that restricts issuance MUST prevent implementations unaware of the
restriction from using the entry, for example by defining a distinct
profile identifier. An unrecognized method or format cannot satisfy
a requirement.
{: #extensibility}

## Public Metadata {#composition}

On every retrieval, including an HTTP 304 response, the Grant Issuer
MUST obtain current Authorization Server Metadata and check each
entry against it. Cached metadata qualifies only if fresh or
successfully revalidated under {{RFC9111}}. Without current metadata,
the retrieval fails and the Grant Issuer MUST NOT reset the age of
the view ({{activation}}).

The Grant Issuer MUST also check entries against newer metadata it
obtains between retrievals. It takes resource identifiers from the
catalog ({{entry}}) and does not use Protected Resource Metadata
to determine whether an entry is usable.

The following checks affect only the entry, not the retrieval. The
Grant Issuer MUST NOT use an entry if any of these conditions holds.

* `authorization_grant_profiles_supported` is present but omits the
  entry's profile.
* `authorization_details_types_supported` is present but omits a
  type listed in the entry.
* The server lacks a grant type needed to redeem a grant permitted
  by the entry ({{profiles}}), even if only an optional binding
  requires that grant type.

A Resource Authorization Server that publishes
`authorization_grant_profiles_supported` MUST list the profile of
every entry it offers.

An entry can include scopes absent from `scopes_supported`. Public
metadata cannot add permissions to an entry.
{: #optional-metadata}

## Activation and Refresh {#activation}

The Grant Issuer activates catalog-based issuance separately for
each agreed profile in a relationship. All profiles share one view.

**Before activation.** Until it activates a profile, the Grant Issuer
MAY review and approve that profile's entries in a staged or
installed view while continuing to use its existing configuration
for that profile. A staged view is a validated view held while no
profile in the relationship is activated. It cannot authorize
issuance.

**At activation.** When it first activates a profile in a relationship,
the Grant Issuer MUST install the latest unexpired validated view in
full and apply only matching approvals ({{installation}}). If no such
view exists, the profile remains unactivated until a retrieval
succeeds. Without an active approval, issuance for that profile stops
({{issuing}}).

**After activation.** Each new validated view MUST replace the
installed view in full, without waiting for approval of new entries.
An empty view withdraws all target tenants. A failed request,
interrupted response, or rejected view MUST NOT change the installed
view or reset its age.

The Grant Issuer MUST NOT resume manual issuance for an activated
profile unless both servers explicitly agree outside this protocol
to end catalog-based issuance for that profile in the relationship.

**View lifetime.** The Grant Issuer MUST configure a finite maximum
age for each relationship. It SHOULD choose an age no longer than
the delay it can tolerate in enforcing a withdrawal during an outage.
It SHOULD refresh the view periodically and after administrative
changes to the relationship.

Age runs from the last successful retrieval or confirmation of the
validated view ({{refresh}}). Staging, approval, and installation
do not reset its age.

A view expires when it reaches its maximum age. The Grant Issuer
MUST NOT install an expired view or issue grants under it. Expiry
does not remove an installed view. A successful HTTP 304 confirmation
resets its age even after expiry.

## Approval and Changes {#installation}

An administrator of the Grant Issuer approves all or part of an
entry for one target tenant. The Grant Issuer MUST limit approval
and catalog-based issuance to the tenants and profiles agreed in
{{as-metadata}}. Listing a tenant or profile cannot establish that
agreement. Removing either from the agreement ends all dependent
approvals. Restoring it requires fresh approval.

An approval MUST preserve every requirement. It can exclude optional
items, restrict methods or formats, or require optional inputs.
Local policy can restrict approval to particular clients or subjects.
Approving a claim, authorization details type, or subject identifier
format does not approve every value it can carry. The Grant Issuer
evaluates those values for each grant ({{issuing}}).

For each approval, the Grant Issuer records the relationship, target
tenant (including the absence of `tenant_id`), catalog `id`, entry
`id`, `revision`, entry rules, and approved values.

A view change MUST NOT create or expand an approval. The following
rules apply to both staged and installed views. Only active approvals
in the installed view permit issuance.

| Event | Effect on approval |
| --- | --- |
| Only presentation text or documentation links change | No change |
| The entry becomes unusable or the view expires | Suspend approval |
| The same entry and revision are usable in an unexpired view | Resume suspended approval |
| The tenant, catalog reference, or entry `id` is withdrawn or replaced | End approval |
| A well-formed entry has a different `revision` | End approval |
{: title="Approval Changes Within a Relationship"}

A malformed entry with the approved `id` in the same catalog suspends
approval regardless of its `revision`. Withdrawal ends even a suspended
approval. An ended approval never resumes.

For example, an administrator approves `messages.read` in {{fig-view}}.
If the server removes the DPoP grant type from its metadata, the
approval is suspended even if the view is unchanged. Restoring the
grant type while the view is unexpired resumes the approval.

Adding `messages.archive` changes the revision and ends the approval.
Even a return to revision `1` needs fresh approval ({{open-issues}}).
{: #example-lifecycle}

If both sets of rules can safely coexist, the Resource Authorization
Server can publish the new rules under a new entry `id` and retain
the old entry for an announced transition period. Administrators
can then approve the new entry before the server withdraws the old
one, avoiding an interruption in issuance.

## Issuing a Grant {#issuing}

Once a profile is activated, the Grant Issuer MUST NOT issue a grant
for that profile in the relationship without an active approval for
an entry in the installed view. It MUST NOT fall back to manual
configuration if the view is empty, has expired, or cannot be refreshed.

The Grant Issuer selects an entry as follows.

1. Determine the profile from the issuance context and trusted
   configuration. The Grant Issuer MUST use only entries for that
   exact profile. Failure to find an approved entry MUST NOT cause
   a switch to another profile.

2. Select one eligible target tenant from the installed view under
   the profile's rules. The Grant Issuer MUST NOT infer the tenant
   from the form of the issuer identifier or the number of tenants.

3. If the request names several resources, the Grant Issuer MUST
   select one or decline issuance. It MUST use exactly one usable
   entry with an active approval for the selected tenant, profile,
   and resource. Local policy chooses among eligible entries.

Where the profile permits, the Grant Issuer MAY grant a subset of
the requested values, omitting any outside the approval. If the
request omits an item required by the entry or approval, the Grant
Issuer MUST skip that entry unless both the profile and local policy
permit supplying the item.

The grant MUST satisfy the profile, entry, approval, and local
policies on clients, subjects, consent, and claim release. The Grant
Issuer evaluates each authorization details object in full. It
MUST bind a grant only to a key or certificate whose possession
the presenter has demonstrated.

The grant MUST identify the Grant Issuer and have the Resource
Authorization Server as its sole audience. The profile MUST enable
that server to determine the relationship, target tenant, and single
approved resource from the signed grant and trusted configuration.
The server MUST reject ambiguous grants and requests to redeem a
grant for a different tenant or resource.

# JWT Authorization Grant Profiles {#profiles}

A mapping specifies how a grant profile uses the catalog. Support
for one mapping does not imply support for another, even if both
use the same JWT type.

The Resource Authorization Server MUST omit unsupported inputs
from entries. If an entry includes an input defined in {{entry}}
that the profile cannot convey, the Grant Issuer MUST skip the entry.

The profile defines its reserved claims and their values. An entry
MUST NOT list reserved claims in `claims`. The Grant Issuer MUST NOT
include any other claim unless the entry lists it and its release
is approved.

ID-JAG and WAG share the following rules.

* Both reserve `iss`, `sub`, `aud`, `iat`, `exp`, `nbf`, `jti`, and
  `scope`. The `iss` and `aud` claims identify the Grant Issuer and
  Resource Authorization Server, respectively, by issuer identifier.
  The `scope` claim contains the selected scope tokens separated by
  spaces.
* The Resource Authorization Server MUST publish `grant_types_supported`.
  The default in {{Section 2 of RFC8414}} supports neither mapping.

## Identity Assertion JWT Authorization Grant {#id-jag}

The profile URI is `urn:ietf:params:oauth:grant-profile:id-jag`.
The Grant Issuer is the IdP Authorization Server in {{ID-JAG}}.
The client obtains an ID-JAG on behalf of the end user, the subject
of the grant. Catalog retrieval is separate from client discovery
({{Section 9.7 of ID-JAG}}). The issuance and redemption rules of
{{ID-JAG}} apply with the constraints in {{processing}}.

### Processing a Token Exchange Request {#id-jag-request}

The IdP processes the token exchange request {{RFC8693}} as specified
in {{Section 4.3.3 of ID-JAG}}.

**Tenant selection.** The IdP selects the issuer and target tenants
({{Section 6.4 of ID-JAG}}) and obtains the client's identifier at
the Resource Authorization Server ({{Section 5.1 of ID-JAG}}). If
it cannot select an eligible target tenant, it MUST return
`invalid_target`. An entry offered to the relationship does not
authorize an individual client.
{: #clients}

**Client and end-user authorization.** Before selecting a resource,
the IdP MUST return `access_denied` if the subject token is valid
but the client or end user lacks authorization for the target
Resource Authorization Server ({{Section 4.3.4.3 of ID-JAG}}).
This includes cases where the selected tenant has active ID-JAG
approvals but none permits the client to act for the end user
({{installation}}).

**Resource selection.** For an authorized client and end user, the
IdP MUST return `invalid_target` if it cannot grant any requested
resource ({{issuing}}), including when no active approval covers
any requested resource. If the request omits `resource`, the IdP
MUST select one default resource it can grant under local policy
and {{issuing}} or return `invalid_target`.

The IdP evaluates candidate entries as follows.

Claims and subject identifiers
: The IdP supplies required claims and `sub_id` from its own sources
  when policy permits their release. Otherwise, it skips the entry.
  For example, the `write` entry in {{fig-alternatives}} requires
  `department`.

Scope
: Within the approval, the IdP MAY grant a subset of the requested
  scopes. If the request includes `scope`, the IdP MUST skip an entry
  that would grant none of the requested scopes. The response cannot
  report an empty scope ({{Section 4.3.4 of ID-JAG}} and
  {{Section 3.3 of RFC6749}}). If no resource remains, the IdP
  returns `invalid_target`. If the request omits `scope`, a predefined
  default scope ({{Section 3.3 of RFC6749}}) can satisfy a requirement
  in {{issuing}}.

Authorization details
: Within the approval, the IdP MAY modify, filter, or omit authorization
  details ({{Section 4.3.3 of ID-JAG}}). It evaluates each resulting
  object in full.

### Mapping an Entry to Claims {#jwt-reserved}

An ID-JAG has the protected `typ` value `oauth-id-jag+jwt` and uses
the claim encodings in {{Section 3.1 of ID-JAG}}.

| Catalog value | ID-JAG claim |
| --- | --- |
| `grant_issuer.issuer` and `grant_issuer.tenant` | `iss` and `tenant` |
| `authorization_server` and target `tenant_id` | `aud` and `aud_tenant` |
| Entry `resource` | `resource` |
| Selected scope tokens | `scope` |
| Objects of selected types | `authorization_details` |
| Additional subject identifier | `sub_id` |
| Grant binding | `cnf` ({{Section 9.11 of ID-JAG}}) |
{: title="Catalog Inputs in an ID-JAG"}

The IdP MUST include the entry's single resource. It MUST include
`tenant` exactly when `grant_issuer` contains `tenant`, and
`aud_tenant` exactly when the selected tenant has a `tenant_id`
({{relationship-view}}). This narrows the tenant rules in
{{Section 4.4.1 of ID-JAG}}.

This mapping also reserves all claims in the table, `client_id`,
and `act`. Claims that require approval include `email`, `aud_sub`,
`auth_time`, `acr`, and `amr`. Although {{Section 3.1 of ID-JAG}}
recommends `email` or `aud_sub`, a Resource Authorization Server
that uses either for subject resolution lists it in the entry so
an administrator can review its disclosure to the client.

### Grant Binding {#id-jag-binding}

The `cnf` claim {{RFC7800}} has one member, determined by the
binding method.

`dpop`
: `jkt` contains the thumbprint of the client's DPoP key {{JWT-DPOP}}.

`mtls`
: `x5t#S256` contains the certificate thumbprint {{RFC8705}}.

When a client presents a valid DPoP proof, {{Section 9.11.1.1 of ID-JAG}}
requires binding the grant to the proof key or the client's certificate.
An entry without `grant_binding` cannot satisfy that request. Resource
Authorization Servers that accept DPoP-bound ID-JAGs SHOULD list
`dpop` in the applicable entries.

If the client presents a valid DPoP proof and no approved entry
permits an available binding for any requested resource, the IdP
returns `invalid_target` for an otherwise authorized client and end
user ({{id-jag-request}}). The error does not identify the missing
binding. Clients SHOULD NOT automatically retry without the proof,
as doing so could yield an unbound grant.

### Grant Types {#jwt-composition}

An entry that lists `dpop` requires
`urn:ietf:params:oauth:grant-type:jwt-dpop`
({{Section 4.1 of JWT-DPOP}}). An entry that permits an unbound
or certificate-bound grant requires
`urn:ietf:params:oauth:grant-type:jwt-bearer`. Advertising ID-JAG in
`authorization_grant_profiles_supported` also requires the bearer
grant type ({{Section 7.2 of ID-JAG}}).

### Example Grant {#example-grant}

For `customer-acme`, the administrator approves only `messages.read`
under revision `1` in {{fig-view}}. The assistant requests both
scopes and proves possession of its DPoP key. The IdP grants read
access only. The resulting ID-JAG contains the following claims.

~~~ json
{
  "iss": "https://idp.example/",
  "tenant": "org-acme",
  "sub": "user-123",
  "aud": "https://ras.example/",
  "aud_tenant": "customer-acme",
  "client_id": "ras-client-789",
  "resource": "https://api.example/messages",
  "scope": "messages.read",
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  },
  "iat": 1788897700,
  "exp": 1788898000,
  "jti": "grant-456"
}
~~~

The application can still deny read access, for example if the
employee's account has been disabled.

## Workload Authorization Grant {#wag}

The profile URI is `urn:ietf:params:oauth:grant-profile:wag`. The
Grant Issuer is the Workload Identity Provider defined in {{WAG}}.
The Agent acts on its own behalf. It presents a WAG with protected
`typ` value `oauth-wag+jwt`. The `sub` claim identifies the Agent
within the matched provider registration.

The provider holds the catalog retrieval credentials.
{{Section 5 of WAG}} prohibits requiring a client registration per
Agent.

### Tenant and Resource Selection {#wag-target}

{{WAG}} leaves issuance to the provider. The provider selects the
tenant and resource based on the intended access and its configuration.
The intended access takes the place of the request in {{issuing}}.
If no approved entry permits issuance, the provider MUST NOT issue
the WAG.

When providers share an issuer identifier, the servers MUST agree
which provider registration corresponds to `grant_issuer.tenant`.
The WAG MUST carry the claim and value from that registration
({{Section 6.3 of WAG}}). The agreed claim MUST be `tenant` or a
claim that this mapping neither reserves nor prohibits ({{profiles}}
and {{wag-inputs}}), other than `nickname` ({{Section 10 of WAG}}).
Each server rejects a registration that names any other claim when
the registration is configured. This mapping then reserves the
agreed claim for the relationship. Whenever the agreed claim changes,
the provider MUST recheck entries against it ({{validation}}).

{{Section 5 of WAG}} allows the Agent to request a resource at
redemption. To preserve the approved target ({{issuing}}), this
mapping adds two constraints.

* The provider MUST include the entry's `resource` in the WAG as
  a single `resource` URI string.
* If the servers have agreed in advance that the matched registration
  fixes the target tenant for the lifetime of the grant, the provider
  MUST NOT issue a WAG under that registration for any other tenant,
  and it can omit `aud_tenant`. Otherwise, if the selected tenant has
  a `tenant_id`, the provider MUST include it as `aud_tenant`.

At redemption, the error rules in {{Section 7 of WAG}} apply. If a
WAG lacks a required claim or contains conflicting target
information, such as an `aud_tenant` other than the tenant the
matched registration fixes, the Resource Authorization Server MUST
reject it with `invalid_grant`. It MUST reject a request for a
different resource with `invalid_target` and restrict the access
token to the signed `resource` even if the request omits `resource`.

### Entry Inputs {#wag-inputs}

This mapping supports `scope` and `claims`. It also reserves `tenant`,
`aud_tenant`, and `resource`. A claim such as `roles` requires approval.
An approved `nickname` is for display only ({{Section 5.1 of WAG}}).

Entries MUST omit `authorization_details`, `sub_id`, and `grant_binding`.
The claims `authorization_details`, `sub_id`, `cnf`, `client_id`, and
`act` MUST NOT appear in the WAG or in the entry's `claims` array.

This mapping uses bearer grants. Redemption requires
`urn:ietf:params:oauth:grant-type:jwt-bearer` in `grant_types_supported`
({{Section 8 of WAG}}). An extension requiring a bound WAG needs a
distinct profile identifier and mapping ({{other-profiles}}).

### Example Entry and Grant {#wag-example}

The following entry could appear alongside the ID-JAG entry in
{{fig-view}}. Issuing a WAG for the same API requires separate
approval of this entry.

~~~ json
{
  "id": "monitor",
  "revision": "1",
  "profile": "urn:ietf:params:oauth:grant-profile:wag",
  "resource": "https://api.example/messages",
  "scope": {
    "requirement": "required",
    "values": [{"scope": "messages.read"}]
  },
  "claims": [{"claim": "roles"}]
}
~~~
{: #fig-wag title="Messages API Entry for a Monitoring Agent"}

In this example, the `tenant` claim distinguishes providers that
share an issuer identifier. The servers have agreed that the
registration fixes the target tenant as `customer-acme`. After
approval of `monitor`, the provider issues a WAG with the following
claims. The grant omits `aud_tenant` and `client_id`.

~~~ json
{
  "iss": "https://idp.example/",
  "tenant": "org-acme",
  "sub": "agent-7f3d",
  "aud": "https://ras.example/",
  "resource": "https://api.example/messages",
  "scope": "messages.read",
  "roles": ["message-monitor"],
  "iat": 1788897700,
  "exp": 1788898000,
  "jti": "grant-789"
}
~~~
{: #fig-wag-grant title="WAG Claims for the Monitoring Agent"}

The Agent cannot redeem this WAG for a different API by changing
the token request.

## Other Grant Profiles {#other-profiles}

A mapping for another JAG profile specifies the following.

* The `profile` URI and how the recipient identifies the grant,
  including the protected `typ` value, if applicable.
* The issuer, subject, presenter, and any client identifier.
* How both servers determine the tenants and resource.
* How the grant conveys each supported input and which claims
  the profile reserves.
* How to represent each binding method and when to require it.
* Which metadata checks apply to redemption.
* Any additional constraints on the profile and, if it defines
  an issuance protocol, how to refuse a request.

# Security Considerations {#security}

The security considerations of {{RFC7521}}, {{RFC7523}}, {{RFC8725}},
{{RFC9700}}, and the applicable grant profile apply.

## Enforcement and Stale Configuration {#sec-stale}

The Resource Authorization Server MUST validate each grant and
enforce its current policy at redemption. A client can present a
grant after the server changes or withdraws the corresponding entry.
Likewise, ending an approval does not invalidate grants already
issued under it.

Grants issued under manual configuration can lack claims that the
mapping requires. The Resource Authorization Server rejects such
grants once it begins enforcing the mapping's redemption rules.
Until then, a grant issued after activation can be redeemed for a
tenant or resource other than the approved one. The servers avoid
this by agreeing that enforcement starts no later than activation
({{as-metadata}}). To keep earlier grants redeemable, the Grant
Issuer can first stop issuing grants that lack those claims, and
enforcement can start once the last of them expires.

A resource can expand the operations a scope permits without changing
its name. Unless the server changes the entry's revision, the Grant
Issuer might never detect the expansion. Using a new scope value
ensures that an administrator approves the expanded access first.

Every revision change in a well-formed entry ends approval, even if
the new rules appear more restrictive. An incorrect comparison could
otherwise allow access beyond what the administrator approved.

A failed refresh cannot tell the Grant Issuer whether the relationship
has ended or the server is unavailable. Ending catalog access prevents
further disclosure of the catalog but leaves the installed view in
place. Until it expires, clients can receive claims in grants the
server will reject. Once it expires, issuance stops for all activated
profiles in the relationship.

To stop issuance sooner, the Resource Authorization Server can serve
a view with no target tenants before ending catalog access. Issuance
for activated profiles stops when the Grant Issuer installs that view
or the previous view expires. The server cannot observe activation,
and retrieval alone does not confirm installation.

## Tenant Isolation {#sec-tenant}

A signing key shared by several issuer tenants can sign assertions
for any of them. The Grant Issuer MUST restrict who can cause it to
sign for each tenant.

The Resource Authorization Server MUST obtain the Grant Issuer's
agreement before adding a target tenant. Otherwise, a tenant
administrator could add a misleadingly named tenant and induce the
Grant Issuer to release claims to it.

The Grant Issuer identifies tenants by issuer and tenant identifiers.
It treats display text as untrusted and shows administrators the
identifiers on which approval depends.

## Protecting Credentials {#sec-cross-jwt}

A catalog access assertion can have the same `iss`, `sub`, and `aud`
as a JWT client assertion. The Resource Authorization Server MUST
apply mutually exclusive validation rules to catalog access assertions,
client assertions, and each kind of grant it accepts
({{Section 3.12 of RFC8725}}). The Grant Issuer SHOULD use a separate
key for client assertions.

The Resource Authorization Server MUST determine the grant profile
from trusted configuration and the validated grant context. It MUST
reject a grant with `invalid_grant` if it cannot determine the
profile unambiguously. A missing required claim or binding MUST NOT
cause the server to select a less restrictive profile.

Replay detection cannot prevent the first use of a stolen assertion.
Requiring client authentication or a DPoP-bound assertion prevents
an attacker from obtaining a catalog access token with the assertion
alone.

Protecting catalog retrieval does not bind the grants described by
the catalog. Anyone who obtains a bearer WAG might be able to redeem
it ({{Section 10 of WAG}}).

## Response Integrity and External References {#sec-external}

The view is unsigned. Its integrity depends on validated metadata
and TLS server authentication. A revision provides no integrity
guarantee. An attacker who alters a view can mislead an administrator
into approving a grant the server never offered. Tampering cannot
override the server's checks at redemption, but the client might
already have received sensitive claims.

The Grant Issuer SHOULD limit response size after decompression
and treat an oversized response as a failed retrieval.

When following a documentation link in the view, the Grant Issuer
MUST NOT send catalog credentials. It SHOULD restrict outbound
destinations to prevent server-side request forgery
({{Section 7.7 of RFC9728}}).

# Privacy Considerations {#privacy}

A view can reveal business relationships, customer names, and the
claims a service requests. The Grant Issuer SHOULD limit access to
stored views and logs to those who manage the relationship. Following
a URI in a view can disclose the relationship to another server's
operator.

A client can read the claims in a grant before redeeming it.
Approving only the claims and subject identifiers needed for the
intended use limits this disclosure. An `aliases` subject identifier
({{Section 3.2.8 of RFC9493}}) can carry several identifiers for the
same subject, such as an email address and a telephone number.
The Grant Issuer applies its release policy to each identifier.

The privacy considerations of the applicable grant profile also apply.

# IANA Considerations {#iana}

## OAuth Authorization Server Metadata Registry {#iana-as-metadata}

IANA is requested to register the following metadata parameter in
the "OAuth Authorization Server Metadata" registry {{RFC8414}}.

Metadata Name:
: `authorization_grant_catalog_endpoint`

Metadata Description:
: URL of the OAuth Authorization Grant Catalog endpoint and resource
  indicator for catalog access tokens

Change Controller:
: IETF

Specification Document(s):
: {{as-metadata}} of this specification

## Media Types Registry {#iana-media-types}

IANA is requested to register the following two media types in the
"Media Types" registry {{RFC6838}}.

### application/oauth-grant-catalog+json

Type name:
: application

Subtype name:
: oauth-grant-catalog+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: Binary. The content is a UTF-8 encoded JSON object {{RFC8259}}.

Security considerations:
: See {{security}} of this specification.

Interoperability considerations:
: N/A

Published specification:
: {{relationship-view}} and {{view-document}} of this specification

Applications that use this media type:
: Resource Authorization Servers that publish catalogs and Grant
  Issuers that retrieve them.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers specified for
  `+json` in {{Section 3.1 of RFC6839}} apply.

Additional information:
: Deprecated alias names for this type: N/A
: Magic number(s): N/A
: File extension(s): N/A
: Macintosh file type code(s): N/A

Person & email address to contact for further information:
: Karl McGuinness, public@karlmcguinness.com

Intended usage:
: COMMON

Restrictions on usage:
: none

Author:
: Karl McGuinness, public@karlmcguinness.com

Change controller:
: IETF

### application/oauth-grant-catalog-access+jwt

Type name:
: application

Subtype name:
: oauth-grant-catalog-access+jwt

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: Binary. The assertion is a JWT consisting of base64url-encoded
  values separated by periods (".").

Security considerations:
: See {{security}} of this specification.

Interoperability considerations:
: N/A

Published specification:
: {{assertion}} of this specification

Applications that use this media type:
: Grant Issuers that request catalog access tokens and Resource
  Authorization Servers that issue them.

Fragment identifier considerations:
: N/A

Additional information:
: Deprecated alias names for this type: N/A
: Magic number(s): N/A
: File extension(s): N/A
: Macintosh file type code(s): N/A

Person & email address to contact for further information:
: Karl McGuinness, public@karlmcguinness.com

Intended usage:
: COMMON

Restrictions on usage:
: none

Author:
: Karl McGuinness, public@karlmcguinness.com

Change controller:
: IETF

Registering `application/oauth-grant-catalog-access+jwt` establishes
`oauth-grant-catalog-access+jwt` as the JOSE `typ` header parameter
value for catalog access assertions ({{assertion}}).

## OAuth Scope Value

OAuth scope values have no IANA registry. This specification requests
no registration for `authorization_grant_catalog.read`
({{token-request}}).

--- back

# Open Questions {#open-issues}
{:numbered="false"}

The RFC Editor is asked to remove this appendix before publication.

* Could OAuth client authentication replace the signed assertion?
  How would a shared client registration identify the issuer tenant?
  [Issue 13](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/13)

* When can approval survive a revision that preserves the approved
  subset? Can approval resume if a withdrawn entry returns?
  [Issue 12](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/12)

* Should the Resource Authorization Server be able to limit view
  lifetime or signal termination when refresh fails? Should expiry
  cause a temporary error?
  [Issue 16](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/16)

* How should an entry identify extensions the Grant Issuer must
  understand?
  [Issue 19](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/19)

* Should an authenticated client be able to discover just the grants
  available to it ({{Section 9.7 of ID-JAG}})?
  [Issue 15](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/15)

# Document History
{:numbered="false"}

This non-normative appendix will be removed before publication.
Numbers in parentheses link to issues and pull requests.

-02

  * Add WAG alongside ID-JAG and define common rules for JWT
    authorization grants ([#37]). Preserve the approved tenant and
    resource at redemption. Reject ambiguous grant profiles and
    prevent fallback to a less restrictive profile.
  * Keep OAuth retrieval. Remove the extension framework, supporting
    metadata, and the rationale and example appendices ([#31]).
    Ignore media type parameters. Require the Resource Authorization
    Server to use the resource identifier from Protected Resource
    Metadata when available. Drop Grant Issuer checks of that
    metadata ([#32]).
  * Require client authentication, a DPoP-bound assertion, or both
    for catalog access. Limit each relationship to one retrieval
    at a time. Check entries against current Authorization Server
    Metadata on every retrieval, including HTTP 304, and whenever
    that metadata changes ([#34]).
  * Limit catalog use to agreed tenants and profiles. Require
    agreement to add tenants, set the start of enforcement, or
    resume manual issuance. Removing a tenant or profile ends its
    approvals.
  * Require `tenant_id` unless the issuer identifier alone identifies
    the tenant. In that case, omit `tenant_id` and list only that
    tenant. Enforce fixed WAG tenant assignments at issuance and
    redemption ([#41]).
  * Allow approval before activation. Require approved entries for
    activated profiles and stop issuance at the local maximum age
    ([#33]). Suspend approval for malformed entries. End approval
    when a tenant, catalog reference, or entry is withdrawn or a
    well-formed entry changes revision. Check revision conflicts
    only against active and suspended approvals.
  * For ID-JAG, skip entries that grant none of the requested scopes
    ([#38]). Return `invalid_target` if no tenant is eligible or no
    requested resource can be granted to an authorized client and
    end user. Retain `access_denied` when the tenant has active
    approvals but none permits the client to act for the end user.
  * Clarify processing and terminology ([#39], [#40]). Introduce
    the catalog before the assistant example ([#42]).

-01

  * Restructure the document without changing requirements ([#30]).

-00

  * Initial version.

[#30]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/30
[#31]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/31
[#32]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/32
[#33]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/33
[#34]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/34
[#37]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/37
[#38]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/38
[#39]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/39
[#40]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/40
[#41]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/41
[#42]: https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/pull/42
