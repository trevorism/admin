## 0.8.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 0.7.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1 and micronaut-ui-auth 2.0.1. Upgraded gson 2.15.0. Frontend:
axios 1.23.0, cypress 16.7.0, eslint-plugin-vue 10.14.0 and vite 8.4.5.

## 0.6.0

Trust only auth's published key set for access and session tokens (micronaut-utility-beans 3.0.0 and micronaut-ui-auth
2.0.0): tokens signed with the former shared HS512 key are refused, and the key set loads at startup and refreshes in
the background, so requests never fetch keys themselves.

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