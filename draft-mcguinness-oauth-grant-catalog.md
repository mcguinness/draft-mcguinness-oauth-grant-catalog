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
grants an authorization server accepts from a trusted issuer. For
each eligible tenant, it identifies the protected resources, grant
profiles, and requirements for issuing grants. This specification
defines how an issuer retrieves and uses the catalog over OAuth.
It specifies mappings for Identity Assertion JWT Authorization Grants
and Workload Authorization Grants and describes how other JWT
authorization grant profiles can use the same catalog.

--- middle

# Introduction {#introduction}

An enterprise wants an assistant to read messages on behalf of its
employees. The enterprise identity provider issues an Identity
Assertion JWT Authorization Grant (ID-JAG) {{ID-JAG}} to the assistant.
The assistant presents the grant to the application's authorization
server to obtain an access token for the Messages API.

What should the identity provider put in the grant? It needs the
enterprise's tenant identifier at the application, the resource
identifier for the API, and the scope value for reading messages. It
also needs to know whether the application requires a grant bound to
the assistant's key. An administrator typically copies these values
from documentation. An error may surface only at redemption, after the
assistant has received the claims in the grant.

OAuth Authorization Server Metadata {{RFC8414}} and Protected Resource
Metadata {{RFC9728}} describe server capabilities. Two enterprises can
discover the same capabilities and have different answers to each of
these questions. Publishing the answers in public metadata would
disclose trust relationships ({{Section 9.7 of ID-JAG}}).

The OAuth Authorization Grant Catalog lets the receiving server
provide a different answer to each enterprise. Once the servers
establish trust and agree on tenants and profiles, the issuing server
retrieves its catalog. An administrator can approve entries
before activating catalog-based issuance. The issuing server then
checks for changes.

The application's authorization server might also accept a Workload
Authorization Grant (WAG) {{WAG}} from a monitoring agent acting on
its own behalf. Access to the same API under that profile requires
a separate entry and approval.
{: #overview}

Once the issuing server activates catalog-based issuance for a
profile, the catalog governs issuance for that profile. If the
issuing server cannot refresh the catalog within a locally
configured maximum age, issuance for activated profiles stops until
a refresh succeeds.

The catalog supplies configuration. Each server still decides whether
to authorize a particular request. Client registration, mapping client
and subject identifiers between servers, and establishing trust are
outside the scope of this specification.

# Conventions and Terminology {#conventions}

{::boilerplate bcp14-tagged}

This specification uses the terms defined in {{RFC6749}} and
{{RFC7523}}. A **JWT authorization grant (JAG)** is a JSON Web Token
(JWT) {{RFC7519}} presented as an authorization grant under
{{Section 2.1 of RFC7523}} or a profile such as {{JWT-DPOP}}.
A **grant profile** defines the grant's
meaning and the rules for issuing and redeeming it.

The **Grant Issuer** issues and signs the grant. The **client**
presents it to the **Resource Authorization Server** for an access
token. The Grant Issuer acts as an OAuth client in its own right
when retrieving the catalog.

A **tenant** is an administrative boundary within an issuer. The
**issuer tenant** belongs to the Grant Issuer. The **target tenant**
belongs to the Resource Authorization Server. A tenant identifier is a
string unique within its issuer. An issuer MUST NOT reassign it to a
different tenant.

A **relationship** connects a Grant Issuer to one Resource
Authorization Server. Its key comprises both issuer identifiers and,
for a multi-tenant Grant Issuer, the issuer tenant identifier.
A **Relationship View** contains all catalog information the Resource
Authorization Server offers that relationship at a given time.

# Catalog Data Model {#data-model}

A Relationship View lists the eligible target tenants. Each tenant
references one catalog. Tenants can share a catalog when the same
entries apply to them. Each entry describes one way to construct a
grant for one protected resource.

In {{fig-view}}, the enterprise is `org-acme` at the identity
provider and `customer-acme` at the application. The application
accepts either or both scopes for the Messages API. It requires the
grant to be bound to a DPoP key {{RFC9449}}. The enterprise can
approve read access alone.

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

## Relationship View {#relationship-view}

The document is a JSON object {{RFC8259}} and MUST conform to I-JSON
{{RFC7493}}. All four top-level members are REQUIRED. Implementations
MUST compare identifiers and protocol values as strings without
normalization ({{Section 6.2.1 of RFC3986}}).
For any member defined in this document, a JSON `null` value
violates the member's type even when the member is optional
({{validation}}).

`authorization_server`
: A string containing the Resource Authorization Server's issuer
  identifier {{RFC8414}}.

`grant_issuer`
: An object with a required `issuer` string containing the Grant
  Issuer's issuer identifier. The `tenant` member MUST be present
  if and only if the Grant Issuer is multi-tenant. Its value is
  the issuer tenant identifier. The Resource Authorization Server
  derives both values from the authenticated relationship.

`tenants`
: An array of objects, one per eligible target tenant. Each object's
  required `grant_catalog` is the string identifier of a catalog in
  `grant_catalogs`. Its `tenant_id` is the target tenant identifier.
  The Resource Authorization Server MUST include `tenant_id` unless
  the server's issuer identifier alone identifies the tenant.
  Each `tenant_id` MUST be unique. The array MUST NOT contain more
  than one tenant object without `tenant_id`.

`grant_catalogs`
: An array containing each referenced catalog exactly once and no
  others. Each catalog has an `id` and an `entries` array of objects
  ({{entry}}). An empty `entries` array offers no grants.

Both arrays are empty when there are no eligible target tenants.
A response contains the whole view in one document.

Catalog and entry `id` values are stable, non-empty strings of at
most 255 UTF-8 octets. Catalog identifiers are unique within a view.
Entry identifiers are unique within a catalog. Tenant objects, catalogs,
and entries can include optional `display` and `description` strings for
presentation to an administrator. These strings have no effect on grant
construction.

## Entry {#entry}

An entry has four required members.

`id`
: The entry identifier ({{relationship-view}}).

`revision`
: An opaque string of at most 255 UTF-8 octets that identifies the
  version of the entry ({{revision}}).

`profile`
: A URI string identifying the grant profile ({{profiles}}). It is
  the same identifier used in `authorization_grant_profiles_supported`
  ({{Section 7.2 of ID-JAG}}). Several profiles can use the same
  OAuth grant type.

`resource`
: A resource indicator {{RFC8707}}, expressed as an absolute URI
  string without a fragment. If the protected resource publishes
  Protected Resource Metadata {{RFC9728}}, the Resource Authorization
  Server MUST use its exact `resource` value in the entry.
  Each grant covers one resource so that every scope and
  authorization detail applies to that resource.

Each of the following members is optional. If a member is absent,
the Grant Issuer MUST omit the corresponding input from the grant.
For example, the absence of `claims` in {{fig-view}} excludes `email`.
The profile determines which claims are reserved ({{profiles}}).

`scope`
: An object with `requirement` and `values`. Each element of `values`
  is an object whose `scope` is a single scope token string
  ({{Section 3.3 of RFC6749}}).

`authorization_details`
: An object with `requirement` and `types`. Each element of `types` is
  an object whose `type` is an authorization details type string
  {{RFC9396}}. A grant can include multiple objects of the same type.
  The entry constrains only their types.

`claims`
: An array of objects. Each object's `claim` is a string naming a
  non-reserved claim. The entry constrains the presence of the claim.
  The Grant Issuer's policy determines which values it can release.

`sub_id`
: An object with `requirement` and `formats`. Each element of `formats`
  is a subject identifier format name from the "Security Event
  Identifier Formats" registry {{RFC9493}}. The grant can carry one
  such identifier in addition to the subject.

`grant_binding`
: An object with `requirement` and `methods`. The `methods` array
  lists grant binding method names. This document defines `dpop` for
  a DPoP key {{RFC9449}} and `mtls` for an X.509 certificate
  {{RFC8705}}. A bound grant uses exactly one method. Client
  authentication and access token binding are separate decisions.

Each input object MUST contain the array named in its definition.
All five arrays, when present, MUST be non-empty. Within each array
the scope tokens, type names, claim names, format names, or method
names MUST be unique strings. Scope, type, and claim objects can
include `display` and `description`. A type object can include
`documentation_uri` and a claim object `definition_uri`. Both are
optional absolute HTTPS URI strings for human reference.

## Required and Optional Inputs {#requirement}

Each of the `scope`, `authorization_details`, `sub_id`, and
`grant_binding` objects in an entry MUST contain a `requirement`
string. A value of `required` means the grant MUST include at least
one listed item. The only other value, `optional`, permits omission
of the entire input. Every item the grant includes MUST be listed.

An individual scope, type, or claim object can also have a
`requirement`, which defaults to `optional`. The grant MUST include
each `required` item. A required type calls for at least one
authorization details object of that type. An optional input MUST NOT
contain a required item. Claims have only individual requirements.

For example, {{fig-view}} requires a scope but leaves both scope
values optional. Adding `"requirement": "required"` to the
`messages.read` object would require `messages.read` even in a grant
that includes `messages.write`.

Within an entry, any selection permitted for one input can accompany
any permitted selection for each other input. The Grant Issuer MUST
NOT combine permissions from different entries to construct a grant.

Suppose the Messages API instead accepts either read or write access
per grant and requires a `department` claim only for write access.
The Resource Authorization Server can replace the `entries` array
in {{fig-view}} with the following array.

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

An entry's rules comprise its profile, resource, permitted inputs,
and requirements. For a given relationship, catalog `id`, and entry
`id`, the Resource Authorization Server MUST change `revision` when
the rules change. It MUST NOT reuse a revision
for different rules. Array order and explicit use of a default value
are immaterial. Changes to presentation strings or documentation links
alone do not require a new revision. When comparing two copies of an
entry, the Grant Issuer considers only the members it understands.

The revision lets the Grant Issuer detect changes to an entry. An
HTTP entity tag applies to the entire document ({{refresh}}).

# Retrieving a Catalog {#oauth-binding}

The Grant Issuer signs a JWT on its own behalf and exchanges it
for a catalog access token. It uses that token to retrieve the
Relationship View during configuration and refresh. The client
that presents the JAG takes no part in retrieval.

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
tenants. They also agree on signing key sources and allowed algorithms.
For catalog access, the servers MUST agree to require client
authentication, DPoP binding of the signed assertion, or both
({{sec-cross-jwt}}).

For catalog retrieval by a multi-tenant Grant Issuer, the servers
use the stable, issuer-specific `tenant` value in {{OpenID.Enterprise}}.
The account categories `personal` and `organization` cannot identify
a tenant. The grant profile determines how the grant identifies
that same issuer tenant.

The Resource Authorization Server MUST publish the following member
in its Authorization Server Metadata {{RFC8414}}.

`authorization_grant_catalog_endpoint`
: The HTTPS URL of the catalog endpoint, as a string without a
  fragment. This URL is also the resource indicator {{RFC8707}} for
  the catalog access token.

The Grant Issuer MUST validate the metadata against the configured
Resource Authorization Server issuer identifier
({{Section 3.3 of RFC8414}}) before using its `token_endpoint` or
`authorization_grant_catalog_endpoint`. The Grant Issuer MUST NOT
use this protocol if either endpoint is absent from the metadata.

## Catalog Access Assertion {#assertion}

A catalog access assertion is a JWT {{RFC7519}} signed by the Grant
Issuer using JSON Web Signature {{RFC7515}}. Its protected header
MUST contain the `typ` value `oauth-grant-catalog-access+jwt` and
an `alg` identifying an asymmetric signature algorithm. The `kid`
header parameter is optional.

The following claims are REQUIRED except where indicated.

`iss` and `sub`
: Both are the Grant Issuer's issuer identifier.

`aud`
: The Resource Authorization Server's issuer identifier as a single
  JSON string.

`tenant`
: The issuer tenant identifier. The Grant Issuer MUST include this
  claim if it is multi-tenant and MUST omit it otherwise.

`iat` and `exp`
: The issuance and expiration times. The assertion MUST expire no
  more than 300 seconds after issuance.

`jti`
: A unique identifier for this assertion.

`cnf`
: Present only for a DPoP-bound assertion. Its sole member, `jkt`,
  contains the thumbprint of the Grant Issuer's DPoP key
  ({{Section 3 of JWT-DPOP}}).

The assertion MUST NOT include `aud_tenant` or identify a target
tenant, application client, end user, or workload. The signed
`tenant` claim lets a multi-tenant Grant Issuer use one client
registration across issuer tenants at a Resource Authorization Server.

For example, the following claims identify the relationship in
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

The Grant Issuer submits the assertion as an authorization grant
({{Section 2.1 of RFC7523}}). The request MUST contain the following
parameters.

`grant_type`
: `urn:ietf:params:oauth:grant-type:jwt-bearer` for an unbound
  assertion or `urn:ietf:params:oauth:grant-type:jwt-dpop` for a
  DPoP-bound assertion ({{Section 4.1 of JWT-DPOP}}).

`assertion`
: The signed catalog access assertion.

`resource`
: The exact `authorization_grant_catalog_endpoint` value.

`scope`
: The single scope value `authorization_grant_catalog.read`.

This example uses client authentication and an unbound assertion.
Line breaks in the body are for display and the assertion is
abbreviated.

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

The Grant Issuer MUST use the protections agreed in {{as-metadata}}.
It authenticates using its registered method when required. A JWT client
assertion MUST have the Resource Authorization Server's issuer
identifier as its sole audience {{RFC10070}}. Without client
authentication, the Grant Issuer MUST use a DPoP-bound assertion
and omit `client_id`.

For a DPoP-bound assertion, the Grant Issuer MUST verify that
`grant_types_supported` lists the DPoP grant type and include the
proof defined in {{JWT-DPOP}}. A Resource Authorization Server that
advertises this grant type and the catalog endpoint MUST support
DPoP-bound catalog access assertions.

## Token Issuance {#token-response}

The Resource Authorization Server MUST issue a catalog access token
only if all of the following checks succeed.

1. Verify the requested resource and scope. For the DPoP grant type,
   validate the DPoP proof under {{Section 5 of JWT-DPOP}}.

2. Validate the assertion under {{Section 3 of RFC7523}} and
   {{assertion}}. Check the protected `typ` and verify the signature
   with an algorithm allowed for the configured issuer {{RFC8725}} and
   a key from the `jwks_uri` in its metadata {{RFC8414}} or provisioned
   for the relationship. Reject expired or future-dated assertions,
   allowing for clock skew. Reject any assertion whose `exp` exceeds
   `iat` by more than 300 seconds, without a skew allowance.

3. Verify that `iss` and the presence and value of `tenant` identify
   a currently authorized relationship. If client authentication
   is required or attempted, authenticate the client and verify
   that the relationship authorizes it to act for the issuer.

4. For the DPoP grant type, verify that `cnf.jkt` matches the
   thumbprint of the key used for the proof. For the bearer grant
   type, reject the request if the assertion contains `cnf`, the
   relationship requires binding, or the client is unauthenticated.

5. Atomically check and record that this is the first accepted use of
   `jti` for this `iss` across all token endpoint instances. Retain
   that record until expiration plus the allowed clock skew. Failed
   requests, including DPoP nonce challenges, do not consume `jti`.

On success the server returns a token response under
{{Section 5.1 of RFC6749}}. It MUST associate the token with the
authenticated relationship and restrict it to the catalog endpoint
and the `authorization_grant_catalog.read` scope. It SHOULD limit
the lifetime to a few minutes and MUST NOT issue a refresh token.
For a DPoP-bound assertion, it MUST bind the token to the same key
and return `DPoP` as the `token_type` ({{Section 6 of JWT-DPOP}}).

The server MUST NOT issue a token for this resource or scope except
in response to a request under {{token-request}}. It MUST NOT accept
a catalog access assertion for client authentication or as a grant
for any other resource or scope.

## Catalog Request and Response {#view-document}

The Grant Issuer sends an HTTP GET request to the catalog endpoint
with the token in the `Authorization` header {{RFC6750}}. For a
DPoP-bound token, it uses the `DPoP` scheme and supplies a proof
under {{Section 7 of RFC9449}}. It MUST send the token only to the
exact URL obtained in {{as-metadata}} and MUST NOT follow redirects.

~~~ http-message
GET /oauth2/grant-catalog HTTP/1.1
Host: ras.example
Authorization: Bearer 2YotnFZFEjr1zCsicMWpAA
Accept: application/oauth-grant-catalog+json
~~~

On every request, including a conditional request, the Resource
Authorization Server MUST validate the token, its resource, scope, and
any sender binding, and verify that the relationship is still
authorized. It MUST select the view solely from the relationship
associated with the token.

A successful GET returns HTTP 200 (OK) with the complete Relationship
View, as in {{fig-view}}, and media type
`application/oauth-grant-catalog+json`. The document MUST reflect
one consistent state of the relationship. The server MUST include
`Cache-Control: no-store` {{RFC9111}}. The Grant Issuer retains the
view as application configuration, separately for each Resource
Authorization Server and relationship.

## Refresh {#refresh}

This protocol is designed for views with up to several thousand
tenant objects. To reduce transfer size, the Grant Issuer SHOULD
advertise supported content codings in `Accept-Encoding` {{RFC9110}}.
The server SHOULD compress the view when the Grant Issuer accepts
a compression method the server supports. Size limits apply after
decompression ({{sec-external}}).

The server SHOULD supply a strong entity tag and support
`If-None-Match` {{RFC9110}}. The Grant Issuer MUST use only the tag
of the view currently staged or installed for that endpoint and
relationship. An HTTP 304 (Not Modified) response confirms the view
whose tag the request carried, but only if the Grant Issuer obtains
current metadata ({{composition}}). The Grant Issuer MUST NOT have
more than one catalog retrieval in progress for the same
relationship.

## Errors {#errors}

The token endpoint uses {{Section 5.2 of RFC6749}} and, for DPoP,
{{Section 5 of JWT-DPOP}}. A missing or incorrect `resource` yields
`invalid_target` {{RFC8707}}. A missing or incorrect `scope` yields
`invalid_scope`. An invalid or replayed assertion, an unauthorized
relationship, a mismatch between the authenticated client and issuer,
or a failure to meet the assertion binding requirement yields
`invalid_grant`.

The catalog endpoint uses {{Section 3 of RFC6750}} and {{RFC9449}}.
An HTTP 401 response with `invalid_token` can indicate an expired
token. The Grant Issuer treats it as a failed retrieval
({{activation}}). Error responses MUST NOT reveal whether other
issuers, tenants, catalogs, or entries exist.

# Using a Catalog {#processing}

## Validating a View {#validation}

The Grant Issuer MUST reject the whole view if any of the following
checks fails.

1. The response media type is `application/oauth-grant-catalog+json`,
   ignoring parameters. The entire document conforms to I-JSON
   {{RFC7493}}. A duplicate JSON member name anywhere, including
   inside an entry, invalidates the document.

2. The `authorization_server` matches the configured Resource
   Authorization Server. The `grant_issuer` matches the issuer and
   issuer tenant for which the Grant Issuer requested the view,
   including the absence of `tenant` where applicable.

3. The document outside its entries conforms to {{relationship-view}}.
   Each entry is an object with a valid `id` unique within its catalog.

The Grant Issuer then checks each entry against {{relationship-view}},
{{entry}}, {{requirement}}, and its profile. An unsupported profile
or malformed entry, such as one with a numeric `display`, makes only
that entry unusable. The Grant Issuer MUST skip it for issuance.

The Grant Issuer MUST reject the whole view if a well-formed entry
matches an active or suspended approval for the same relationship,
catalog `id`, entry `id`, and `revision` but has different rules
({{revision}}).

The Grant Issuer SHOULD tell administrators why it rejected a view
or cannot use an entry.

The Grant Issuer MUST ignore unknown JSON members. An extension that
restricts issuance MUST prevent implementations unaware of the
restriction from using the entry, for example by using a distinct
profile identifier. An unrecognized method or format cannot satisfy
a requirement.
{: #extensibility}

## Public Metadata {#composition}

On each catalog retrieval, including HTTP 304, the Grant Issuer MUST
obtain current Authorization Server Metadata and check every entry
against it. Cached metadata qualifies only if fresh or successfully
revalidated under {{RFC9111}}. If current metadata is unavailable,
the retrieval fails and the Grant Issuer MUST NOT reset the view's
age ({{activation}}).

The Grant Issuer MUST also check entries against newer metadata it
obtains between retrievals. The Grant Issuer takes resource
identifiers from the catalog ({{entry}}) and does not use Protected
Resource Metadata to decide whether an entry is usable.

The following conditions make individual entries unusable without
invalidating the retrieval. The Grant Issuer MUST NOT use an entry
if any of them holds.

* The Resource Authorization Server publishes
  `authorization_grant_profiles_supported` and omits the entry's
  profile.

* The Resource Authorization Server publishes
  `authorization_details_types_supported` and omits a type that the
  entry lists.

* The Resource Authorization Server lacks a grant type required to
  redeem a grant permitted by the entry ({{profiles}}), even if
  only an optional binding needs it.

A Resource Authorization Server that publishes
`authorization_grant_profiles_supported` MUST list the profile of every
entry it offers.

An entry can include scopes omitted from `scopes_supported`.
Public metadata cannot add permissions to an entry.
{: #optional-metadata}

## Activation and Refresh {#activation}

The Grant Issuer activates catalog-based issuance separately for each
agreed profile in a relationship ({{issuing}}). Activating one profile
does not activate another. Before activating a profile, the Grant
Issuer MAY review and approve that profile's entries in a staged or
installed view while continuing to use its existing configuration
for that profile. A staged view cannot authorize issuance. Without
prior approvals, issuance for an activated profile stops until an
administrator approves entries.

After activating a profile, the Grant Issuer MUST NOT resume manual
issuance for it unless both servers explicitly agree outside this
protocol to end catalog use for that profile in the relationship.

The Grant Issuer MUST configure a finite maximum age for each
relationship. It SHOULD choose an age no longer than the delay it
can tolerate in enforcing a withdrawal during an outage. Age runs
from successful retrieval of the validated view or its most recent
confirmation ({{refresh}}). Staging, approval, and installation do
not reset that clock.

A view expires when it reaches its maximum age. The Grant Issuer
MUST NOT install an expired view or issue grants under it. An
installed view remains installed after expiry. A successful HTTP 304
confirmation ({{refresh}}) resets its age even after expiry.

When it first activates a profile in a relationship, the Grant Issuer
MUST install the latest validated view as a whole and apply only
matching approvals ({{installation}}).
Thereafter, each new validated view MUST replace the installed view
in full without waiting for approval of new entries. An empty view
withdraws all target tenants. A failed request, interrupted response,
or rejected view MUST NOT change the installed view or reset its age.

The Grant Issuer SHOULD refresh periodically and after administrative
changes to the relationship.

## Approval and Changes {#installation}

An administrator of the Grant Issuer approves all or part of an entry
for one target tenant. The Grant Issuer MUST restrict approval and
catalog-based issuance to the tenants and profiles agreed under
{{as-metadata}}. Listing a tenant or profile cannot establish that
agreement. Removing a tenant or profile from the agreement ends all
approvals that depend on it. Restoring it requires fresh approval.

Approval MUST preserve every requirement
but can exclude optional items, restrict methods or formats, or
require optional inputs. Local policy can limit approval to specific
clients or subjects. Approving a claim, authorization details type,
or subject identifier format does not approve every value it can
carry. The Grant Issuer applies its policies to the values in each
grant ({{issuing}}).

The Grant Issuer records the relationship, target tenant (including
an absent `tenant_id`), catalog `id`, entry `id`, `revision`, the
entry's rules, and approved values with each approval.

A view change MUST NOT create or expand an approval. The following
rules apply to staged and installed views. Withdrawal ends even a
suspended approval. A malformed entry with the approved `id` in the
same catalog suspends the approval regardless of its `revision`.
Only active approvals in the installed view permit issuance.

| Event | Effect on approval |
| --- | --- |
| Only presentation text changes | No change |
| The entry becomes unusable or the view expires | Suspend approval |
| The same entry and revision are usable in an unexpired view | Resume suspended approval |
| Tenant, catalog reference, or entry `id` is withdrawn or replaced | End approval permanently |
| A well-formed entry has a different `revision` | End approval permanently |
{: title="Approval Changes Within a Relationship"}

For example, an administrator approves `messages.read` in
{{fig-view}}. Updated server metadata removes the DPoP grant type.
The approval is suspended, even if the view is unchanged. Restoring
the grant type while the view is unexpired resumes the approval.

Adding `messages.archive` changes the entry's revision and ends
the approval. Reverting to revision `1` still requires fresh
approval ({{open-issues}}).
{: #example-lifecycle}

When both sets of rules can safely coexist, the Resource Authorization
Server can publish the new rules under a new entry `id` and keep the
old entry for an announced transition period. Administrators can
approve the new entry before the server withdraws the old one,
avoiding an interruption in issuance.

## Issuing a Grant {#issuing}

Once the Grant Issuer activates a profile ({{activation}}), it
MUST NOT issue a grant for that profile in that relationship without
an active approval for an entry in the installed view. It MUST NOT
fall back to manual configuration if the view is empty, has expired,
or cannot be refreshed.

The Grant Issuer determines the applicable profile from the issuance
context and trusted configuration. It MUST use only entries for that
exact profile. Failure to find an approved entry MUST NOT cause a
switch to a different profile.

The Grant Issuer selects one eligible target tenant from the
installed view under the profile's rules. It MUST NOT infer the
tenant from the issuer identifier's form or the number of tenants
listed.

If an issuance request names several resources, the Grant Issuer MUST
select one of them or decline issuance. It MUST use exactly one
usable entry with an active approval for the selected tenant, profile,
and resource. Local policy chooses among eligible entries.

Where the profile permits, the Grant Issuer MAY grant a subset of
the requested values, omitting any outside the approval. If an
item required by the entry or approval was not requested, the
Grant Issuer MUST skip that entry unless both the profile and local
policy permit supplying the item.

The grant MUST satisfy the profile, entry, approval, and local
policies on clients, subjects, consent, and claim release. The Grant
Issuer evaluates each authorization details object in full.

The grant MUST identify the Grant Issuer and have the Resource
Authorization Server as its sole audience. The profile MUST enable
the Resource Authorization Server to determine the relationship,
target tenant, and single approved resource from the signed grant
and trusted configuration. The server MUST reject ambiguous grants
and requests to redeem a grant for a different tenant or resource.
The Grant Issuer MUST bind a grant only to a key or certificate
whose possession the presenter has demonstrated.

# JWT Authorization Grant Profiles {#profiles}

A profile mapping defines how to use the catalog with a JAG.
Support for one mapping does not imply support for another, even
when both use the same JWT type. This section defines common rules
and mappings for ID-JAG and WAG. {{other-profiles}} lists what a
mapping for another profile specifies.

The Resource Authorization Server MUST omit unsupported inputs
from entries. The Grant Issuer MUST skip an entry if it contains
an input defined in {{entry}} that the profile cannot convey.
The entry MUST NOT list reserved claims in `claims`. The Grant
Issuer MUST NOT include any other claim unless the entry lists it
and its release is approved. The profile governs the values of
reserved claims.

The following mappings use `iss` for the Grant Issuer's issuer
identifier and `aud` for the Resource Authorization Server's issuer
identifier. Both reserve `iss`, `sub`, `aud`, `iat`, `exp`, `nbf`,
`jti`, and `scope`. Selected scope tokens form the space-separated
`scope` claim. For both mappings, the Resource Authorization Server
MUST publish `grant_types_supported` in its metadata. If omitted,
the default in {{Section 2 of RFC8414}} supports neither mapping.

## Identity Assertion JWT Authorization Grant {#id-jag}

For the `urn:ietf:params:oauth:grant-profile:id-jag` profile, the
Grant Issuer is the IdP Authorization Server in {{ID-JAG}}. The
ID-JAG issuance and redemption rules apply with the additional
constraints in {{processing}}.
The subject is the end user. The client obtains the ID-JAG on the
end user's behalf. Retrieval by the Grant Issuer is separate from
client discovery under {{Section 9.7 of ID-JAG}}.

The IdP Authorization Server selects the issuer and target tenants
under {{Section 6.4 of ID-JAG}} and obtains the client's identifier
at the Resource Authorization Server under {{Section 5.1 of ID-JAG}}.
If it cannot select an eligible target tenant, it MUST return
`invalid_target`.
A relationship-wide entry does not establish eligibility for an
individual client.
{: #clients}

The IdP Authorization Server processes the Token Exchange request
{{RFC8693}} under {{Section 4.3.3 of ID-JAG}}. Before selecting a
resource, it MUST return `access_denied` if the subject token is
valid but the client or end user lacks authorization for the target
Resource Authorization Server ({{Section 4.3.4.3 of ID-JAG}}).
This includes the case where the selected target tenant has active
ID-JAG approvals but none permits the client to act for the end
user ({{installation}}).

For an authorized client and end user, the IdP Authorization Server
MUST return `invalid_target` if it cannot grant any requested resource
under {{issuing}}, including when no active approval covers any
requested resource. If the request omits `resource`, it MUST select
one default resource it can grant under local policy and {{issuing}}
or return `invalid_target`.

The IdP Authorization Server supplies required claims and `sub_id`
from its own sources when local policy permits their release.
Otherwise it skips the entry. For example, the `write` entry in
{{fig-alternatives}} requires the IdP to supply `department`.

If the request includes `scope`, the IdP Authorization Server MUST
skip an entry under which it can grant none of the requested scope
values, because the response cannot report an empty granted scope
({{Section 4.3.4 of ID-JAG}}). If this leaves no resource it can
grant, it returns `invalid_target` ({{Section 4.3.3 of ID-JAG}}).

Within the approval, the IdP Authorization Server MAY grant a subset
of the requested scopes and MAY modify, filter, or omit authorization
details under {{Section 4.3.3 of ID-JAG}}. It evaluates each resulting
object in full. If the request omits `scope`, a predefined default
scope ({{Section 3.3 of RFC6749}}) can satisfy a requirement under
{{issuing}}.

### Mapping an Entry to Claims {#jwt-reserved}

The JWT has the protected `typ` value `oauth-id-jag+jwt`. The
following claims carry the catalog inputs, using the encodings in
{{Section 3.1 of ID-JAG}}. The IdP Authorization Server MUST include
the entry's single resource. It MUST include `tenant` exactly when
the view's `grant_issuer` has `tenant`, and `aud_tenant` exactly
when the selected tenant has a `tenant_id` ({{relationship-view}}).
This narrows the tenant rules of {{Section 4.4.1 of ID-JAG}}.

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

This mapping also reserves the claims in the table, `client_id`,
and `act`. Claims subject to approval include `email`, `aud_sub`,
`auth_time`, `acr`, and `amr`.
{{Section 3.1 of ID-JAG}} recommends `email` or `aud_sub`. A Resource
Authorization Server that uses either for subject resolution lists
it so that the administrator can review its disclosure to the client.

For `dpop`, the sole member of `cnf` {{RFC7800}} is `jkt`, the
thumbprint of the client's DPoP key {{JWT-DPOP}}. For `mtls`, it is
`x5t#S256`, the certificate thumbprint {{RFC8705}}.

When the client presents a valid DPoP proof, ID-JAG requires binding
the grant to the proof key or the client's certificate
({{Section 9.11.1.1 of ID-JAG}}). An entry without `grant_binding`
cannot satisfy that request. If no approved entry permits an
available binding for any requested resource, the IdP Authorization
Server returns `invalid_target` for an otherwise authorized client
and end user ({{id-jag}}). The error does not identify the missing
binding. Clients SHOULD NOT automatically retry without the proof,
as doing so could yield an unbound grant.

Resource Authorization Servers that accept
DPoP-bound ID-JAGs SHOULD list `dpop` in the applicable entries.

### Grant Types {#jwt-composition}

An entry listing `dpop` requires
`urn:ietf:params:oauth:grant-type:jwt-dpop`
({{Section 4.1 of JWT-DPOP}}). An entry permitting an unbound or
certificate-bound grant requires
`urn:ietf:params:oauth:grant-type:jwt-bearer`. Advertising ID-JAG in
`authorization_grant_profiles_supported` also requires the bearer
grant type ({{Section 7.2 of ID-JAG}}).

### Example Grant {#example-grant}

The administrator approves only `messages.read` for `customer-acme`
under revision `1` in {{fig-view}}. The assistant requests both
scopes and proves possession of its DPoP key. The IdP grants only
read access. The resulting ID-JAG has the following claims.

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

The assistant cannot obtain `messages.write` under this approval.
The application can still deny read access, for example if the
employee's account has been disabled.

## Workload Authorization Grant {#wag}

For `urn:ietf:params:oauth:grant-profile:wag`, the Grant Issuer is
the Workload Identity Provider in {{WAG}}. The Agent acts on its
own behalf and presents a grant with protected `typ`
`oauth-wag+jwt`. Its `sub` identifies
the Agent within the matched provider registration. Catalog
retrieval credentials belong to the provider. {{Section 5 of WAG}}
forbids requiring a client registration per Agent.

The provider selects the tenant and resource from the intended
access and its configuration. The intended access takes the place
of the issuance request in {{issuing}}. If no approved entry permits
issuance, it MUST NOT issue the WAG. {{WAG}} leaves issuance to the
provider.
Redemption uses the error rules in {{Section 7 of WAG}}.

### Tenant and Resource Selection {#wag-target}

Where providers share an issuer identifier, the servers MUST
agree which provider registration corresponds to
`grant_issuer.tenant`. The grant MUST carry the claim and value
from that registration ({{Section 6.3 of WAG}}). The claim name
is reserved, so the Grant Issuer MUST recheck entries against it
({{validation}}) whenever the agreed claim changes.

In {{Section 5 of WAG}}, the Agent can request a resource at
redemption. To meet {{issuing}}, this mapping adds two constraints
to {{WAG}}. The provider MUST include the entry's `resource` as a
single `resource` URI string. It MUST include the selected
`tenant_id`, when present, as `aud_tenant` unless the servers have
agreed in advance that the matched registration fixes the target
tenant for the lifetime of the grant.

The Resource Authorization Server MUST reject a WAG with a missing
required claim or conflicting target information as `invalid_grant`.
It MUST reject a token request for a different resource with
`invalid_target` and restrict the access token to the grant's
`resource` even if the request omits `resource`.

### Entry Inputs {#wag-inputs}

This mapping supports `scope` and `claims`. It also reserves
`tenant`, `aud_tenant`, and `resource`. A claim such as `roles`
needs approval. The `nickname` claim, if approved, is for display only
({{Section 5.1 of WAG}}).

This mapping uses bearer grants. Entries MUST omit
`authorization_details`, `sub_id`, and `grant_binding`. The claims
`authorization_details`, `sub_id`, `cnf`, `client_id`, and `act`
MUST NOT appear in the grant or be listed in `claims`.
Redemption requires `urn:ietf:params:oauth:grant-type:jwt-bearer`
in `grant_types_supported` ({{Section 8 of WAG}}).
An extension requiring a bound WAG needs a distinct profile
identifier and mapping ({{other-profiles}}).

### Example Entry and Grant {#wag-example}

The following entry could appear alongside the ID-JAG
entry in {{fig-view}}. The provider can issue a WAG for reading
messages only after separate approval of this entry.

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

Suppose the provider shares its issuer identifier with others and
uses `tenant` to tell them apart, and the servers have agreed that
its registration fixes the target tenant as `customer-acme`. After
approval of `monitor`, the provider issues a WAG with protected
`typ` `oauth-wag+jwt` and the following claims. It omits
`aud_tenant` and `client_id`.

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

* the `profile` URI and how the recipient distinguishes the grant,
  including its protected `typ` value when applicable;
* the issuer, subject, presenter, and any client identifier;
* how both servers determine the tenants and resource, and how
  the grant conveys each supported entry input;
* reserved claims, how each binding method is represented and when
  it is required, and the metadata checks for redemption;
* any additional constraints on the profile and, if it defines an
  issuance protocol, how to refuse a request.

# Security Considerations {#security}

The security considerations of {{RFC7521}}, {{RFC7523}}, {{RFC8725}},
{{RFC9700}}, and the applicable grant profile apply.

## Enforcement and Stale Configuration {#sec-stale}

The Resource Authorization Server MUST validate each grant and
enforce its current policy at redemption. A client can present a
grant after the entry has changed or disappeared. A resource can
expand the operations allowed by a scope without changing its name.
The revision signals such a change only if the Resource Authorization
Server updates it.
Using a new scope value for expanded access ensures that the Grant
Issuer must approve it before including it in a grant.

Even a change that appears to narrow an entry requires fresh
approval when its revision changes. A Grant Issuer that incorrectly
classifies the change as a restriction could expand access beyond
what the administrator approved.

A failed refresh leaves the Grant Issuer unable to distinguish an
outage from termination of the relationship. Ending catalog access
prevents further disclosure but cannot recall an installed view.
Until that view expires, clients may receive claims in grants
the Resource Authorization Server rejects.
An outage longer than the maximum age stops issuance for the
relationship. To stop issuance sooner, the Resource Authorization
Server can serve a view with no target tenants before ending catalog
access. Issuance stops when the Grant Issuer installs that view or
the previous view expires. Retrieval alone does not confirm installation.

## Tenant Isolation {#sec-tenant}

A key shared by several issuer tenants can sign assertions for all
of them. The Grant Issuer MUST restrict who can cause it to sign for
each tenant. The Resource Authorization Server MUST obtain the
Grant Issuer's agreement before adding a target tenant. Otherwise a
tenant administrator could add a misleadingly named tenant and induce
the Grant Issuer to release claims to it.

The Grant Issuer identifies tenants by issuer and tenant identifiers.
It treats display text as untrusted input and shows administrators
the identifiers on which an approval will depend.

## Protecting Credentials {#sec-cross-jwt}

A catalog access assertion can have the same `iss`, `sub`, and `aud`
as a JWT client assertion. The Resource Authorization Server MUST
apply mutually exclusive validation rules for catalog access
assertions, client assertions, and each kind of grant it accepts
({{Section 3.12 of RFC8725}}). The Resource Authorization Server
MUST determine the applicable profile from trusted configuration and
the validated grant context, and MUST reject a grant if it cannot
determine the profile unambiguously. The absence of a required claim
or binding MUST NOT cause it to select a less restrictive profile.
The Grant Issuer SHOULD use a separate key for client assertions.

Replay detection cannot prevent the first use of a stolen assertion.
Requiring client authentication or a DPoP-bound assertion ensures
that possession of the assertion alone is insufficient to obtain a
catalog access token.

Protecting catalog retrieval does not bind the grants described
by the catalog. Anyone who obtains a bearer WAG may be able to
redeem it. See {{Section 10 of WAG}}.

## Response Integrity and External References {#sec-external}

The view is unsigned. Its integrity depends on validated metadata and
TLS server authentication. A revision provides no integrity guarantee.
An attacker who alters a view can mislead an administrator into
approving a grant the Resource Authorization Server never offered.
The client could receive sensitive claims even if the server rejects
the grant. Altering the view cannot override the server's checks at
redemption.

The Grant Issuer SHOULD limit response size after decompression and
treat an oversized response as a failed retrieval.

When following a documentation link in the view, the Grant Issuer
MUST NOT send catalog credentials. It SHOULD restrict outbound
destinations to prevent server-side request forgery
({{Section 7.7 of RFC9728}}).

# Privacy Considerations {#privacy}

A view can disclose business relationships, customer names, and
which claims a service requests. The Grant Issuer SHOULD restrict
access to stored views and logs to those who manage the corresponding
relationship. Retrieving a URI from the view may disclose the
relationship to the operator of another server.

An `aliases` subject identifier ({{Section 3.2.8 of RFC9493}}) can
carry several identifiers for the same subject, such as an email
address and a telephone number. The Grant Issuer applies its release
policy to each of them.

A claim released in a grant can be visible to the client before
redemption. Administrators should approve only the claims and
subject identifiers needed for the intended use. The privacy
considerations of the applicable grant profile also apply.

# IANA Considerations {#iana}

## OAuth Authorization Server Metadata Registry {#iana-as-metadata}

This specification requests registration of the following value in the
"OAuth Authorization Server Metadata" registry established by
{{RFC8414}}.

Metadata Name:
: `authorization_grant_catalog_endpoint`

Metadata Description:
: URL of the OAuth Authorization Grant Catalog endpoint, which is also
  the resource indicator for requesting a catalog access token

Change Controller:
: IETF

Specification Document(s):
: {{as-metadata}} of this specification

## Media Types Registry {#iana-media-types}

This specification requests registration of the following media types
in the "Media Types" registry, in the manner described in {{RFC6838}}.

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
: Binary. A document of this type is a JSON object {{RFC8259}} encoded
  in UTF-8.

Security considerations:
: See {{security}} of this specification.

Interoperability considerations:
: N/A

Published specification:
: {{relationship-view}} and {{view-document}} of this specification

Applications that use this media type:
: Authorization servers that publish an OAuth Authorization Grant
  Catalog, and authorization servers that retrieve one to issue grants.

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
: Binary. A catalog access assertion is a JWT, which is a sequence of
  base64url-encoded values separated by period (".") characters.

Security considerations:
: See {{security}} of this specification.

Interoperability considerations:
: N/A

Published specification:
: {{assertion}} of this specification

Applications that use this media type:
: Authorization servers that request a catalog access token for an
  OAuth Authorization Grant Catalog, and authorization servers that
  issue one.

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

The registration of `application/oauth-grant-catalog-access+jwt`
establishes the `typ` JOSE header parameter value
`oauth-grant-catalog-access+jwt` used by catalog access assertions
({{assertion}}).

## OAuth Scope Value

No IANA registry exists for OAuth scope values, and this specification
requests no registration for `authorization_grant_catalog.read`
({{token-request}}).

--- back

# Open Questions {#open-issues}
{:numbered="false"}

The RFC Editor is asked to remove this appendix before publication.

* Could OAuth client authentication replace the signed assertion?
  How would a shared client registration identify the issuer tenant?
  [Issue #13](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/13)

* When can approval survive a revision that preserves the approved
  subset, or the return of a withdrawn entry?
  [Issue #12](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/12)

* Should the Resource Authorization Server be able to limit the
  maximum age or signal termination when refresh fails? Should an
  expired view cause a temporary error?
  [Issue #16](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/16)

* How should an entry mark extensions the Grant Issuer must understand?
  [Issue #19](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/19)

* Should an authenticated client be able to discover just the grants
  available to it ({{Section 9.7 of ID-JAG}})?
  [Issue #15](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/15)

# Document History
{:numbered="false"}

The RFC Editor is asked to remove this appendix before publication.

-02

* Define common rules for JWT authorization grant profiles and add
  a WAG mapping alongside ID-JAG. Require each profile to preserve
  the approved tenant and resource at redemption.

* Retain the OAuth retrieval protocol. Remove the extension framework,
  supporting metadata, rationale, and example appendices.

* Drop Grant Issuer checks of Protected Resource Metadata
  ([issue #32](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/32)).
  Require the Resource Authorization Server to use the resource
  identifier published there when available.

* Restrict catalog use to agreed tenants and profiles. Require a
  change to that agreement before reverting to manual configuration.
  Removing a tenant or profile from the agreement ends its approvals.

* Ignore media type parameters when validating a view.

* Require client authentication, a DPoP-bound assertion, or both
  when requesting a catalog access token.

* Require approved catalog entries for each profile once it is
  activated. Allow review and approval before activating each
  profile. Require a local maximum age and stop issuance at expiry.

* Check current Authorization Server Metadata on every retrieval,
  including HTTP 304, and recheck entries when metadata changes.
  Allow one retrieval at a time for each relationship.

* Change the error from `access_denied` to `invalid_target` when an
  authorized client and end user cannot obtain a grant for any
  requested resource. Retain `access_denied` when the selected tenant
  has active ID-JAG approvals but none permits the client to act for
  the end user.

* Skip an entry under which an ID-JAG would grant none of the
  requested scope values.

* Limit revision conflict checks to active and suspended approvals
  in the same relationship.

* Require fresh approval after withdrawal of a tenant, catalog
  reference, or entry, or a revision change in a well-formed entry.
  A malformed entry suspends approval.

-01

* Editorial restructuring; no normative changes.

-00

* Initial version.
