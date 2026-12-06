# Sign-in confirmation

Pass 1, approved. Context: Identity. Changes [domain-model](domain-model.md), [api](api.md), [sign-in identities](sign-in-identities.md), [Google and passkey sign-in](google-and-passkey-sign-in.md) and [headless agents](headless-agents.md); unchanged objects are not repeated. Decision record: ADR 65.

Four calls need a recent sign-in: `MintEnrollmentKey`, `MintMachineKey`, `StartPasskeyRegistration` and `RemoveEmailSignIn`. Today "recent" means the calling session was issued in the last 10 minutes, so a phone signed in last week can do none of them without signing out and in again, which makes a new session device: a new push endpoint, the old one's undelivered messages gone, and another row in Devices. No app can do it in place.

A sign-in confirmation lets the person holding a session prove again, with a passkey and user verification, that they are its human. The session then counts as signed in at that moment. The session, its device id, its endpoint and its deliveries are untouched.

## Ubiquitous language

| Term | Meaning | Stored or derived |
|---|---|---|
| Sign-in confirmation | The session's human confirmed it with a passkey assertion over a challenge bound to this session. The latest one per session | Stored (`identity.sign_in_confirmations`) |
| Sign-in confirmation challenge | 32 random bytes bound to one session, single use, expiring 5 minutes after issue. At most one live per session | Stored (`identity.sign_in_confirmation_challenges`) |
| Signed in at | The later of the session's `createdAt` and its confirmation's `confirmedAt`. "A recent sign-in" is a signed-in-at within the last 10 minutes | Derived |

`createdAt` keeps its meaning, when Identity issued the device; Messaging's reads of it are unchanged.

## Domain model

### Identity

#### Device (changed)

Owned, for a `session` device only:

- `SignInConfirmation` (value object, 0..1): `passkeyId` (UUID, the passkey that confirmed), `confirmedAt` (Timestamp). A later confirmation replaces it.
- `SignInConfirmationChallenge` (value object, 0..1): `challenge` (32 bytes), `expiresAt` (5 minutes after issue). A later challenge replaces it.

Derived: `signedInAt` = the later of `createdAt` and `SignInConfirmation.confirmedAt`.

Behaviors:

- `BeginSignInConfirmation()`: issues the session's challenge, replacing any earlier one. Refused unless the device is a session, its human is not suspended, passkeys are on, and the human holds a passkey. Returns the challenge, the RP ID and the human's credential ids.
- `ConfirmSignIn(challenge, assertion)`: spends the session's challenge whatever the outcome; the challenge must be this session's and live, and the assertion must verify (`Passkey.VerifyAssertion`, user verification required, the counter advanced in the same transaction) against one of the human's passkeys. Then records the confirmation with that passkey and now.

`RequireRecentSignIn` reads `signedInAt` where it read `createdAt`.

Invariants:

- A confirmation exists only from a verified assertion by one of the session human's passkeys, over a challenge bound to this session.
- A confirmation freshens only the session that asked. A confirmation on the phone never makes another session recent.
- A challenge is checked at most once.
- Removing the confirming passkey removes the confirmation.

Relationships:

| With | Kind | Cardinality |
|---|---|---|
| `SignInConfirmation` | has-a (from a session `Device`) | 1 to 0..1 |
| `SignInConfirmationChallenge` | has-a (from a session `Device`) | 1 to 0..1 |
| `Passkey` (from the confirmation) | references | n to 1 |

No state machine: a confirmation has no lifecycle beyond replacement and cascade.

## Caller classes

No new class. A human session reaches both RPCs. A machine key, a puppet, an enrollment key and a connector device are `CALLER_NOT_ALLOWED`.

## API

### IdentityService (new RPCs)

| RPC | Caller | Authz | Request | Response | Errors | Idempotency | Domain behavior |
|---|---|---|---|---|---|---|---|
| `StartConfirmSignIn` | Human session | Self; not suspended; passkeys on; the human holds a passkey. Terms-exempt: it gates `RemoveEmailSignIn`, a safety path | empty | `challenge` (32 bytes), `rp_id`, `allow_credential_ids` (repeated bytes, the human's passkeys) | `PASSKEY_REQUIRED` (no passkey), `ACCOUNT_SUSPENDED`, `CALLER_NOT_ALLOWED`, `unavailable` (passkeys off) | Each call replaces the session's challenge; an earlier one stops working | `Device.BeginSignInConfirmation` |
| `ConfirmSignIn` | Human session | As `StartConfirmSignIn`; then the assertion verified against one of the caller's passkeys over the caller session's live challenge, user verification set. Terms-exempt | `challenge`, `credential_id`, `client_data_json`, `authenticator_data`, `signature` | empty | `PASSKEY_INVALID` (any verification failure, unknown, replaced or expired challenge, a credential not the caller's: one answer), `ACCOUNT_SUSPENDED`, `CALLER_NOT_ALLOWED`, `FIELD_INVALID`, `unavailable` | The challenge is spent whatever the outcome; a retry needs a new challenge | `Device.ConfirmSignIn`; emits none |

### Changed rules

`MintEnrollmentKey`, `MintMachineKey`, `StartPasskeyRegistration` and `RemoveEmailSignIn`: "a session issued in the last 10 minutes" becomes "a session signed in in the last 10 minutes: issued, or confirmed with `ConfirmSignIn`". `RECENT_SIGN_IN_REQUIRED` and its place (checked first) are unchanged.

### Rate limits

None new. A human session and a single-use challenge bound to it bound both calls; one live challenge per session bounds the rows.

Proto: `identity.proto` gains the two RPCs and their messages. No new error reason or type.

## Domain events

None. Both transitions write Identity's own rows and no other context reads them.

## Data layer

Migration `00048_sign_in_confirmation.sql` (number at build time).

```sql
CREATE TABLE identity.sign_in_confirmation_challenges (
    device_id  uuid        PRIMARY KEY REFERENCES identity.devices (id) ON DELETE CASCADE,
        -- one live challenge per session: StartConfirmSignIn upserts on it.
        -- Serves ConfirmSignIn's spend, DELETE ... WHERE device_id = $1 AND
        -- challenge = $2 RETURNING expires_at
    challenge  bytea       NOT NULL CHECK (octet_length(challenge) = 32),
    expires_at timestamptz NOT NULL
);

CREATE TABLE identity.sign_in_confirmations (
    device_id    uuid        PRIMARY KEY REFERENCES identity.devices (id) ON DELETE CASCADE,
        -- the latest confirmation of the session: ConfirmSignIn upserts on it.
        -- Serves the credential lookup's LEFT JOIN for signed-in-at
    passkey_id   uuid        NOT NULL REFERENCES identity.passkeys (id) ON DELETE CASCADE,
        -- the passkey that confirmed; removing it withdraws the confirmation
    confirmed_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX sign_in_confirmations_passkey_idx ON identity.sign_in_confirmations (passkey_id);
    -- serves the cascade from identity.passkeys
-- STORE-ENFORCED (beyond SQL): device_id in both tables names a session
-- device; passkey_id names a passkey of that device's human
```

An expired challenge stays until the session's next `StartConfirmSignIn` or the device goes: one row per session at most, so no sweep.

Normal form: both tables are 5NF, one fact keyed by the session it is about, no nullable column. They are two tables because a challenge and a confirmation are different facts with different lifetimes: one table would need nullable columns whose meaning depends on which fact the row holds.

## Apps

Every app, on `RECENT_SIGN_IN_REQUIRED` from any of the four calls: `StartConfirmSignIn`, the platform passkey prompt, `ConfirmSignIn`, then the same call again, once.

- iOS and Mac: `ASAuthorizationPlatformPublicKeyCredentialProvider` with the response's RP ID and `allow_credential_ids` as the allowed credentials. A cancelled prompt ends quietly, with no error and no retry.
- Linux and Windows desktop: the joinsock.com passkey page through the browser, as desktop passkey sign-in.
- `PASSKEY_REQUIRED` from `StartConfirmSignIn`: the current copy for `RECENT_SIGN_IN_REQUIRED` stays ("Sign in again, then try that.").
- `PASSKEY_INVALID` from `ConfirmSignIn`: "That passkey isn't set up for this account."

## Threats

| Threat | Mitigation |
|---|---|
| A stolen session confirming itself | Needs a user-verified assertion from one of the human's own passkeys |
| A confirmation on one device freshening a stolen session elsewhere | Both the challenge and the confirmation are keyed by the calling session. A copied token of the same session is the same session: it is freshened too, and can replace the challenge to make a confirm fail. Revoking the session ends both |
| Replaying an assertion | The challenge is single use, bound to the session, and replaced by the next `StartConfirmSignIn`; the counter must advance where the authenticator keeps one (synced passkeys report 0) |
| A confirmation outliving its passkey | It cascades with the passkey |

## Cross-check

| Transition | API | Event | DDL |
|---|---|---|---|
| `Device.BeginSignInConfirmation` | `StartConfirmSignIn` | none: Identity's own row | `identity.sign_in_confirmation_challenges` upsert |
| `Device.ConfirmSignIn` | `ConfirmSignIn` | none: no other context reads it | challenge delete, `identity.passkeys.sign_count` update, `identity.sign_in_confirmations` upsert |
| Recent sign-in check | the four gated RPCs | none | `identity.devices.created_at` and `identity.sign_in_confirmations.confirmed_at`, read |

## Open questions

- A human with no passkey still has to sign out and in to add one, since `StartPasskeyRegistration` needs a recent sign-in. Confirming with Apple, Google or an email code would close that; left for when it bites.
