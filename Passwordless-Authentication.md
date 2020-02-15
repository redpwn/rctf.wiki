## Token types
* `auth` tokens are for direcrly authenticating against other API routes.
* `team` tokens are intended to be shared with other team members, so that they can complete the [Team-based login](#team-based-login) flow.
* `verify` tokens are sent to a user's email address, and are used to verify that a user controls the address. They expire after 10 minutes, and are used in the [Registration and verification-based login](#registration-and-verification-based-login) flow.

## Registration and verification-based login
### `POST /api/v1/auth/submit`
This sends an email to the address contained in `.email`, with a token of kind `verify`. If `.register` is true, then the account must not currently exist. If `.register` is false, the account must currently exist.
```json
{
  "email": "example@example.com",
  "name": "team name",
  "eligible": true,
  "register": true
}
```
##### Response
```json
{
  "kind": "goodVerifySent",
  "message": "The account verification email was sent.",
  "data": null
}
```
### `POST /api/v1/auth/verify`
This endpoint converts the `verify` token contained within the email sent in the previous step into a `team` token and an `auth` token. Each `verify` token can only be used once.
```json
{
  "verifyToken": "abcd"
}
```
##### Response
```json
{
  "kind": "goodVerify",
  "message": "The email was verified.",
  "data": {
    "authToken": "abcd",
    "teamToken": "abcd"
  }
}
```
The `team` token can be shared with all members of the team. The `auth` token can be directly used for authentication with other API endpoints.

## Team-based login
### `POST /api/v1/auth/login`
This sends an email to the address contained in `.email`, with a token of kind `verify`. If `.register` is true, then the account must not currently exist. If `.register` is false, the account must currently exist.
```json
{
  "teamToken": "abcd"
}
```
##### Response
```json
{
  "kind": "goodLogin",
  "message": "The login was successful.",
  "data": {
    "authToken": "abcd"
  }
}
```
This `auth` token is equivalent to an `auth` token obtained from the [Registration and verification-based login](#registration-and-verification-based-login) flow.
