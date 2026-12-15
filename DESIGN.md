# Why the grant catalog works this way

These notes adapt the [design rationale in the published -01 draft](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-grant-catalog-01#appendix-D)
to the [current draft](draft-mcguinness-oauth-grant-catalog.md). They
explain design choices and carry no protocol requirements.

## What belongs in a view?

Public metadata can describe capabilities shared by many customers.
Two enterprises using the same API may have different eligible tenants,
scopes, or requirements for disclosing employee information. A view
gives each enterprise the configuration for its own relationship.

The catalog describes what a server accepts independently of the
credentials used to retrieve it. Changing a catalog endpoint or rotating
a retrieval credential need not invalidate an administrator's approval.

## Why send a complete view?

Each tenant references one catalog in the same response. Several
tenants can share one catalog. This lets the Grant Issuer check all
references before replacing the previous view. A missing entry in a
validated replacement means withdrawal. A dropped connection partway
through a download leaves the previous view intact.

This costs bandwidth when a small part of a large view changes.
Compression reduces that cost, and conditional requests avoid sending
an unchanged view. A future incremental protocol would need a way to
detect missing updates and recover a consistent view.

## Why represent alternatives as separate entries?

Suppose reading messages needs no employee attributes and writing
requires a department. Combining both scopes in one entry with an
optional department would allow writing without that claim. Making it
required would disclose the department even for reading. Separate
entries express both choices without a language for conditional rules.

One resource per grant also tells the administrator exactly which API
each scope and authorization detail applies to. Listing claims such as
`email` and `email_verified` separately lets the administrator decide
whether to release each value to the client.

## Why use an opaque revision?

The server can use a counter or another identifier without requiring
both parties to canonicalize JSON. Fixing a spelling error in a label
can preserve a revision. Changing the permitted scopes requires a new
one. The entity tag has a separate job of identifying the complete
representation for HTTP refresh.

Fresh approval avoids having to infer whether a changed entry still
preserves the administrator's intent. [Issue #12](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/12)
tracks when approval might safely carry over.

## Why sign a retrieval assertion?

The signature ties the requested relationship to the issuer of the
grants. A multi-tenant issuer can sign its tenant identifier while using
one client registration. A signing key shared by several tenants still
requires controls on who can sign for each tenant. [Issue #13](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/13)
considers how client authentication could identify the same relationship.

## Why omit a client inventory?

An inventory would disclose client registrations and require the two
servers to keep that list synchronized. Registration and client
identifier mapping already happen outside catalog retrieval. A narrower
view for a single authorized client could avoid exposing the entire
inventory. [Issue #14](https://github.com/mcguinness/draft-mcguinness-oauth-grant-catalog/issues/14)
tracks that possibility.
