## 0.5.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

Routes that require `admin` refuse tokens that carry a tenant claim (micronaut-security-utils 3.3.0), so listing and
creating tenants stays with platform admins.

## 0.4.1

Show an empty permission set as "unrestricted" instead of "none". A user or app with no permissions set carries no
permissions claim, which passes every permission check.

## 0.4.0

Move the session onto the shared auth libraries. Authorization still comes from
/api/whoami, which is the only thing that can tell a global admin from a tenant
admin.

## 0.3.0

Some UI/UX fixes and add create user.

## 0.2.0

First implementation

## 0.1.0

Cloned shell from template