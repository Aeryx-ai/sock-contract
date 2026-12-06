# Headless agents

Pass 1, approved. Contexts: Identity (pairing, enrollment keys), Messaging (pairing push, owner-direct limits). Changes [domain-model](domain-model.md), [api](api.md), [events](events.md) and [cli](cli.md); unchanged objects are not repeated. Decision record: ADR 64.

Sock is the comms channel between a developer and their own headless agents: autonomous jobs, schedulers and agent harnesses running on machines nobody is watching. Provider apps own interactive and remote sessions; Sock does not compete there. Pass 1 serves semi-long-lived machines (a home server, a dev box, a VM). CI and ephemeral environments come later.

The bar is that an agent reaches its owner with no minting and no copying per machine or per agent. Today that takes `sock login`, `sock machine-key create`, `sock machine-key use` and a project directory; this spec replaces those with one key kept in dotfiles and a Face ID tap per machine.

What changes:

- **Enrollment key.** A human makes one in the app, once, and puts it in their dotfiles or provisioning as the file `~/.config/sock/enrollment_key` (read by services that load no shell profile) or `SOCK_ENROLL`. It can do one thing: ask the human's phone to pair a machine. Making a new one revokes the old.
- **Pairing.** On a box with an enrollment key and no machine key, the first `sock token` (or SDK call) asks the hub to pair. The human's phones get a push, "Pair `trig`?", with the host name, OS and the address the hub saw. Approve with Face ID (a passkey assertion with user verification) and the box receives its own machine key, saved to its config file. Deny, or ignore it for 10 minutes, and the box gets nothing.
- **`sock token`.** The binary is the one credential helper. It returns a puppet token for the calling project, doing whatever is missing: pair, create the project puppet, mint and cache its token. The Go SDK calls the same code as a library; other SDKs and curl call `sock token`.
- **Agent names.** An agent is the project puppet of the directory it runs in: the git repository when there is one, else the name in `--name` or `SOCK_NAME`, else the working directory, the user and the host together (`<dir> <user>@<host>`). A job started by a service manager in `/` or `$HOME` works without flags.
- **Verbs.** `notify` (one way, to the owner), `ask` (block until the owner replies, print the reply) and `listen` (the owner messages the agent unprompted). `notify` is `NotifyOwner`; `ask` is client-side, built on `NotifyOwner` and `Subscribe`; `listen` exists. While an `ask` is open, the owner's next message in the direct goes to it, not to a `listen` running as the same puppet on the box.
- **Revoking a machine key cuts off its agents.** `RevokeDevice` on a machine key also deletes every puppet token that key minted, so a lost box stops talking. The puppets stay with the owner; pairing the box again mints new tokens for them.
- **Owner-direct limits go.** The owner-direct buckets on puppet posts into the owner's direct are removed, and with them solicited replies (ADR 24), which existed only to exempt posts from those buckets. The per-puppet send bucket (`puppet_sends_per_minute`, platform 60) stays.

The owner's passkey is the root of trust. An enrollment key on many boxes is cheap to leak: it can only ask. A machine key is per box and revoked per box.

## Approaches

| Approach | Trade-off | Outcome |
|---|---|---|
| Credential handling in every SDK | Nothing to install beyond the SDK; every language repeats pairing, the puppet cache and its locking, and the copies drift | Rejected |
| The binary as credential helper (`sock token`), the Go SDK importing the same package | One implementation of the security-sensitive part; SDKs in new languages stay a few dozen lines; the binary must be installed | Chosen |
| The hub creates puppets by name for an enrollment key, which sends directly | Simplest client; a leaked enrollment key then acts as every agent, undoing the phone approval | Rejected |
| Code pairing (`sock pair` prints a code, the app takes it) instead of an enrollment key | No secret in dotfiles; needs a person reading the box's output, which an agent started by a service manager never has | Deferred |
| Keys derived offline from one root key | One secret to guard, but the root would sit on every box, and a derived key skips the phone approval | Rejected |

## Ubiquitous language

| Term | Meaning | Stored or derived |
|---|---|---|
| Enrollment key | `sock_ek_<device id>_<secret>`: a human's device whose only power is `StartPairing`. At most one live per human | Stored (`identity.devices`, kind `enrollmentKey`) |
| Pairing | One box asking, through an enrollment key, to receive a machine key; lives 10 minutes | Stored (`identity.pairings`) |
| Pairing token | `sock_pr_<pairing id>_<secret>`: the box's claim on its pairing, shown once by `StartPairing`, hashed at rest. Distinct from the enrollment key so another holder of the enrollment key cannot collect this box's machine key | Stored as a hash |
| Reported host | What the box says about itself: host name and OS. Attacker-chosen when the enrollment key has leaked | Stored |
| Seen address | The client address the hub saw on `StartPairing`, as rate limiting derives it. Not chosen by the box | Stored |
| Pairing approval | The owner approved with a passkey assertion bound to the pairing | Stored (`identity.pairing_approvals`) |
| Pairing denial | The owner denied | Stored (`identity.pairing_denials`) |
| Pairing confirmation challenge | A passkey challenge bound to one human and one pairing | Stored (`identity.pairing_confirmation_challenges`) |
| Ask | An agent's question to its owner, answered by the owner's next message in the direct | Not stored: client-side |

## Domain model

### Identity

#### DeviceKind (changed)

Gains `enrollmentKey`, prefix `sock_ek_`. An enrollment key belongs to a human. It reaches only `StartPairing`; every other RPC answers `CALLER_NOT_ALLOWED` before any lookup. It is not an endpoint: `Device.IssueEnrollmentKey` emits nothing, so Messaging never learns of it.

#### Device (changed behaviors)

- `IssueEnrollmentKey(human, label)` (factory): an `enrollmentKey` device. In the same transaction, deletes the human's existing enrollment key, which cascades its live pairings. At most one live per human.

- `Issue` of a puppet token by `MintPuppetToken` or `CreatePuppet` from a machine key records the key as the token's minter (`PuppetTokenMinter`).
- `Revoke()` of a machine key: deletes, in the same transaction, every puppet token device whose minter is this key, then the key (its `PuppetCreator` rows go as before). Tokens a session minted for the same puppets, and connector devices, stay.

Invariants added: a human holds at most one `enrollmentKey` device (partial unique index); no puppet token outlives the machine key that minted it.

#### PuppetTokenMinter (new)

Value object, owned by the puppet token `Device` it describes. `machineKeyId` (UUID): the machine key that minted the token. Exists only for tokens a machine key minted. Relationships: `Device` (the token) has-a, 1 to 0..1; `Device` (the machine key) references, n to 1.

#### Pairing (new)

Entity, aggregate root. One box between `Start` and `Finish` or expiry.

| Field | Type | Meaning |
|---|---|---|
| `id` | UUID | Made by `Start`, in the pairing token |
| `humanId` | UUID | The enrollment key's human; the only human who may answer |
| `enrollmentKeyId` | UUID | The enrollment key device that started it. Revoking the key ends the pairing |
| `secretHash` | 32 bytes | SHA-256 of the pairing token's secret |
| `hostName` | string | Reported, 1 to 64 characters, the label the machine key is issued with |
| `os` | string | Reported, 1 to 32 characters of `[a-z0-9_-]` (Go's `GOOS`: `linux`, `darwin`, `windows`) |
| `seenAddress` | IP address | The hub's view of the client address at `Start`, no port |
| `createdAt` | Timestamp | |
| `expiresAt` | Timestamp | 10 minutes after `createdAt` |
| `polledAt` | Timestamp | The last `Finish` (`Start` counts as one); paces polling |

Later facts are their own objects, at most one of the two per pairing:

- `PairingApproval` (value object, owned): `passkeyId` (the passkey that confirmed), `approvedAt`.
- `PairingDenial` (value object, owned): `deniedAt`.

Behaviors:

- `Start(enrollmentKey, hostName, os, seenAddress)` (factory): a fresh secret; returns the pairing and the pairing token, once. Refused when the human has 3 live pairings, or has started 10 in the last hour. Emits `PairingRequested`.
- `BeginConfirmation(human)`: issues a `PairingConfirmationChallenge` for this human and pairing. Refused unless the pairing is the human's, live and unanswered, and the human has a passkey.
- `Approve(human, challenge, assertion)`: spends the challenge whatever the outcome; the assertion must verify (`Passkey.VerifyAssertion`, user verification required) against one of the human's passkeys for that challenge. Refused unless live and unanswered. Refused when the human holds 10 live machine keys, so the owner learns it on the phone, not the box.
- `Deny(human)`: refused unless live and unanswered. Needs no passkey.
- `Finish(secret, now)`: the box's collection. The secret must match in constant time before expiry; sooner than 5 seconds after the last poll is `RATE_LIMITED`. Unanswered: pending. Approved: `Device.IssueMachineKey(human, hostName)` and the pairing is deleted in the same transaction; at 10 live machine keys (a race with `Approve`'s check), `LIMIT_REACHED` and the pairing is deleted. Denied: `PAIRING_DENIED` and the pairing is deleted.

Every mutation locks the pairing row first and reads its approval and denial after.

Invariants:

- A pairing token is shown once, at `Start`.
- A pairing is finished at most once: `Finish` deletes it.
- A pairing holds at most one answer: an approval or a denial, never both.
- An approval exists only with a verified passkey assertion from the pairing's own human, over a challenge bound to this pairing.
- Only `Finish` issues the machine key, and only to the holder of the pairing token.

Relationships:

| With | Kind | Cardinality |
|---|---|---|
| `Device` (the enrollment key) | references | n to 1 |
| `Account` (the human) | references | n to 1 |
| `PairingApproval` | has-a | 1 to 0..1 |
| `PairingDenial` | has-a | 1 to 0..1 |
| `PairingConfirmationChallenge` | has-a | 1 to n, n ≥ 0 |
| `Passkey` (from the approval) | references | n to 1 |

States:

| From | To | Trigger |
|---|---|---|
| (none) | pending | `Start` |
| pending | approved | `Approve` |
| pending | denied | `Deny` |
| approved | (deleted) | `Finish`: machine key issued, or `LIMIT_REACHED` |
| denied | (deleted) | `Finish` |
| any | (deleted) | expiry (swept on the next `Start`), or the enrollment key revoked |

Anything unlisted is refused by the aggregate.

#### PairingConfirmationChallenge (new)

Value object, owned by `Pairing`. `challenge` (32 random bytes), `humanId`, `expiresAt` (5 minutes after issue, never after the pairing's). Spent by the one `Approve` that presents it, whether it succeeds or fails. The passkey challenge kinds of [Google and passkey sign-in](google-and-passkey-sign-in.md) stay apart from it because it binds a different thing.

### Messaging

#### Endpoint (changed)

Unchanged fields. The push worker gains a second kind of push, a pairing push, sent to every push-registered endpoint of the pairing's human (below).

#### Owner-direct limits (removed)

`Conversation.Post` by a puppet into its owner's direct no longer draws the 6 an hour per puppet and 20 an hour per owner buckets. The per-puppet send bucket is drawn as for any puppet post.

### Diagrams

```mermaid
stateDiagram-v2
    [*] --> pending: Start
    pending --> approved: Approve (passkey)
    pending --> denied: Deny
    approved --> [*]: Finish issues machine key
    denied --> [*]: Finish says denied
    pending --> [*]: expiry or enrollment key revoked
```

```mermaid
erDiagram
    DEVICE ||--o{ PAIRING : "enrollment key starts"
    PAIRING ||--o| PAIRING_APPROVAL : "approved by"
    PAIRING ||--o| PAIRING_DENIAL : "denied by"
    PAIRING ||--o{ PAIRING_CONFIRMATION_CHALLENGE : "confirmed with"
    PASSKEY ||--o{ PAIRING_APPROVAL : "confirms"
```

```mermaid
sequenceDiagram
    participant Box as sock token (box)
    participant Hub
    participant Phone as Sock app (phone)
    Box->>Hub: StartPairing(enrollment key, host, os)
    Hub-->>Box: pairing token, poll interval
    Hub-)Phone: push: Pair trig?
    loop every 5 s
        Box->>Hub: FinishPairing(pairing token)
        Hub-->>Box: pending
    end
    Phone->>Hub: StartApprovePairing(id)
    Hub-->>Phone: challenge
    Phone->>Phone: Face ID
    Phone->>Hub: ApprovePairing(id, assertion)
    Box->>Hub: FinishPairing(pairing token)
    Hub-->>Box: machine key (once)
    Box->>Hub: CreatePuppet, then NotifyOwner as the puppet
```

## Configuration

No new variable. Pairing approval needs passkeys on (`SOCK_PASSKEY_RP_ID` set); with them off, `StartPairing` answers `unavailable`, since no pairing could be approved.

## Caller classes

Changes to [api](api.md), Caller classes. New:

| Class | Authenticates with | Trusted to assert | Never trusted to assert |
|---|---|---|---|
| Enrollment key | `Authorization: Bearer sock_ek_<device id>_<secret>`, from `MintEnrollmentKey`, shown once, hashed at rest. Reaches only `StartPairing`; every other RPC answers `CALLER_NOT_ALLOWED` before any lookup | Nothing. The server derives the human from the key | The host name and OS it reports (shown to the owner as reported); the address (the hub reads its own) |
| Pairing box | `pairing_token` `sock_pr_<id>_<secret>` in the request body of `FinishPairing`, which is otherwise anonymous | That it started this pairing | Anything else; it is not a device |

Human gains `MintEnrollmentKey`, `ListPairings`, `StartApprovePairing`, `ApprovePairing` and `DenyPairing`. A machine key, a puppet and an enrollment key are `CALLER_NOT_ALLOWED` from all five.

`MintMachineKey` now needs a session signed in in the last 10 minutes, refusing `RECENT_SIGN_IN_REQUIRED` first, for the reason `MintEnrollmentKey` does: otherwise a stolen older session gets a machine key with no pairing, push or Face ID.

## API

### IdentityService (new RPCs)

| RPC | Caller | Authz | Request | Response | Errors | Idempotency | Domain behavior |
|---|---|---|---|---|---|---|---|
| `MintEnrollmentKey` *terms* | Human | Self, from a session signed in in the last 10 minutes (issued, or confirmed with `ConfirmSignIn`): an enrollment key can put machine keys on boxes, so a stolen older session must not make one | `label` 1 to 64 characters | `token` (`sock_ek_…`, once), `device` (`Device`) | `RECENT_SIGN_IN_REQUIRED` (checked first), `FIELD_INVALID` | Not idempotent: each call replaces the human's key | `Device.IssueEnrollmentKey`; emits none |
| `StartPairing` | Enrollment key | The key's human is not suspended and has current terms; passkeys on. Under 3 live pairings and 10 started in the last hour, both per human, counted under the human's limits lock | `host_name` 1 to 64 characters, `os` matching `^[a-z0-9_-]{1,32}$` | `pairing_token` (`sock_pr_…`, once), `expires_at`, `poll_interval` (5 seconds) | `FIELD_INVALID`, `LIMIT_REACHED` (3 live), `RATE_LIMITED` (10 an hour; `Retry-After`), `TERMS_NOT_ACCEPTED`, `unavailable` (passkeys off) | Not idempotent: each call opens a pairing and pushes | `Pairing.Start`; deletes expired pairings first. Emits `PairingRequested` |
| `FinishPairing` | Pairing box (anonymous) | `pairing_token` parses and names a live pairing whose hash matches in constant time; a token naming none draws the anonymous sign-in bucket and is `PAIRING_INVALID`; a call sooner than `poll_interval` after the last is `RATE_LIMITED` with `Retry-After` and changes nothing | `pairing_token` | Exactly one of `machine_key` (`token` `sock_mk_…` once, `device` `Device`) or `pending` (`retry_after`) | `PAIRING_INVALID` (unknown, expired, spent, wrong secret), `PAIRING_DENIED` (spent), `LIMIT_REACHED` (10 machine keys; spent), `RATE_LIMITED`, `ACCOUNT_SUSPENDED`, `unavailable` | Safe to repeat while pending; a result spends the pairing and a repeat is `PAIRING_INVALID` | `Pairing.Finish`, then `Device.IssueMachineKey` in the same transaction; emits none (a machine key is not an endpoint) |
| `ListPairings` | Human | Own pairings only | empty | repeated `Pairing` (`id`, `host_name`, `os`, `seen_address`, `created_at`, `expires_at`), live and unanswered, newest first | none beyond the common | Read | read of the human's pending pairings |
| `StartApprovePairing` *terms* | Human | The pairing is the caller's, live and unanswered; another human's id is `NOT_FOUND`. The caller holds a passkey | `pairing_id` | `challenge` (32 bytes), `rp_id`, `allow_credential_ids` (repeated bytes, the caller's passkeys) | `NOT_FOUND`, `PASSKEY_REQUIRED` (no passkey), `LIMIT_REACHED` (10 machine keys), `unavailable` (passkeys off) | Each call issues a challenge; earlier live ones stay valid until spent or expired | `Pairing.BeginConfirmation` |
| `ApprovePairing` *terms* | Human | As `StartApprovePairing`; then the assertion verified against one of the caller's passkeys over a live challenge bound to this pairing and caller, user verification set | `pairing_id`, `challenge`, `credential_id`, `client_data_json`, `authenticator_data`, `signature` | empty | `NOT_FOUND`, `PASSKEY_INVALID` (any verification failure, unknown or expired challenge: one answer), `PAIRING_ANSWERED`, `LIMIT_REACHED`, `FIELD_INVALID` | The challenge is spent whatever the outcome; a second approval of an approved pairing is `PAIRING_ANSWERED` | `Pairing.Approve` (`Passkey.VerifyAssertion` advances the passkey's counter in the same transaction); emits none |
| `DenyPairing` | Human | The pairing is the caller's and live; another human's is `NOT_FOUND`. Terms-exempt: a safety path | `pairing_id` | empty | `NOT_FOUND`, `PAIRING_ANSWERED` | A second deny of a denied pairing succeeds; denying an approved one is `PAIRING_ANSWERED` | `Pairing.Deny`; emits none |

Revoking an enrollment key is `RevokeDevice`, unchanged; `ListDevices` lists it as kind `enrollmentKey`.

`RevokeDevice` (changed): on a machine key, `Device.Revoke` also deletes the puppet tokens it minted (above), in the same transaction. Its row in [api](api.md) changes from "its puppets stay, the owner's alone" to "its puppets stay, the owner's alone; the puppet tokens it minted are revoked with it". No wire change.

Proto: `identity.proto` gains the seven RPCs, their messages and `Pairing`; `types.proto` gains `DEVICE_KIND_ENROLLMENT_KEY = 4`; `errors.proto` gains `PAIRING_INVALID` (`unauthenticated`), `PAIRING_DENIED` (`permission_denied`), `PAIRING_ANSWERED` (`failed_precondition`) and `PASSKEY_REQUIRED` (`failed_precondition`), numbered after the highest reason at build time.

### MessagingService (changed rules)

`NotifyOwner` and `Send` into the owner's direct: the owner-direct buckets and their `RATE_LIMITED` reason in those rows are removed. `RATE_LIMITED` stays for the per-puppet send bucket. Solicited replies (ADR 24, `messaging.owner_direct_solicitations` and the "Solicited replies" paragraph of [api](api.md)) are removed with the buckets: nothing is left for them to exempt. The live buckets (60 an hour per puppet, 200 an hour per owner) had drifted from `api.md`'s 6 and 20; removing both settles it.

### Rate limits

Added to [api](api.md): `StartPairing` is limited per human as its row says, not per network: the enrollment key names the human, and a leaked key is the case to bound. `FinishPairing` naming a live pairing is paced by its `polled_at`; one naming none draws the anonymous sign-in bucket. `ApprovePairing` and `DenyPairing` draw nothing new: a human session and a single-use challenge bound them.

Removed from [api](api.md): the "Puppet to owner" paragraph.

## CLI

Changes to [cli](cli.md):

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock token` | none, or as needed: `StartPairing` and `FinishPairing`; `CreatePuppet`, `MintPuppetToken` (through the project puppet cache) | `--project <dir>` (default the working directory; `CLAUDE_PROJECT_DIR` wins when set, as `--as-puppet`); `--name <name>` (or `SOCK_NAME`) | The project puppet's token alone on stdout. Resolution is today's `client.ResolvePuppet`, its sources and precedence unchanged, with one step added last: when it finds no machine key, the enrollment key from `SOCK_ENROLL`, else `~/.config/sock/enrollment_key`, pairs the box and the new key is saved as the config file's `machine_key`, with the URL from the same source as the enrollment key (`SOCK_URL` with `SOCK_ENROLL`, the config file's `url`, else the default hub, with the file), then resolution runs again. The project: the git repository of `--project` when there is one (unchanged); else `--name`; else the directory itself, the puppet named `<dir basename> <user>@<host>` (cut to 64), `/` named `root`; today's "no project directory" refusal goes. Pairing prints to stderr "waiting for approval on your phone (pairing `<host>`)" and polls until a result or `expires_at`. Nothing applies: "no machine key: set SOCK_ENROLL to your enrollment key (Sock app, Settings, Agents)", exit non-zero. `PAIRING_DENIED`: "pairing denied on your phone; delete `<stamp>` to ask again", exit non-zero, and the stamp (`${XDG_STATE_HOME:-~/.local/state}/sock-integrations/pair-denied-<first 16 hex of sha256(enrollment key)>`, 0600) makes every later pairing with that key refuse "pairing was denied on your phone; delete `<stamp>` to ask again" until it is deleted. A `RATE_LIMITED` or transient `StartPairing` is retried, honoring `Retry-After`, within the 10 minutes. Expiry: "pairing not approved within 10 minutes" |
| `sock notify [text...]` | as `sock token`, then `NotifyOwner` | text or stdin; `--project` | `sent <message id>` to stderr |
| `sock ask [text...]` | as `sock token`, then `NotifyOwner`, then `Subscribe` as the puppet unless a `sock listen` of the same puppet runs | text or stdin; `--project`; `--timeout <duration>` (default 24h), bounding the wait for the answer, not pairing or waiting for another ask | Blocks until the first message the owner posts into the direct after the ask; prints its text on stdout and acks it. Deliveries posted before the ask, or in other conversations, are left unacked for whoever else reads them. Timeout: exit 2, nothing on stdout. One open ask per project puppet: a second `sock ask` for the same puppet on the box waits on a lock until the first returns. Priority over `listen`: an open ask registers in the puppet's state directory; a `sock listen` for the same puppet hands the owner's next message in the direct to it instead of running `--exec`, and does not ack it. While such a listener runs (it holds a lock in the puppet's state directory) the ask opens no stream, so it leases none of the listener's other deliveries; if the listener goes, the ask subscribes itself. The mechanism (a socket or a file beside the puppet cache) is the builder's |
| `sock enrollment-key create` | `MintEnrollmentKey` | `--label` (default `enrollment`) | Token on stdout once, device id on stderr; warns on stderr that the previous enrollment key, if any, is revoked |
| `sock listen` | unchanged | gains `--project` and `--name`: as the project puppet `sock token` resolves, never pairing | unchanged |

`~/.config/sock/enrollment_key` holds the key alone and is read only; nothing writes it but the person, so it can live in dotfiles beside a config file the box writes. Mode 0600 is checked, as the config file's is. `sock machine-key create` and `sock machine-key use` stay for anyone who prefers them.

The resolution lives in `sock-client`'s `ResolvePuppet`, extended as above. The directory fallback reaches every caller; pairing happens in `sock token`, `notify`, `ask` and `client.Auto`. Listeners, `--as-puppet` and `sock-mcp` use the paired key and never pair: a service manager's restart or an MCP server's start must not wait up to 10 minutes on the phone. Without a machine key and with an enrollment key at hand they fail with "no machine key: run sock token once to pair this machine (needs SOCK_ENROLL)".

## SDK

Go: `sock-go-sdk` keeps its scope rule (no config files, project resolution or sign-in). Its `Client` gains `Notify(ctx, text)` (`NotifyOwner`) and `Ask(ctx, text) (string, error)` with `sock ask`'s semantics, the context carrying the timeout; `Listen` is unchanged. Zero config comes from `sock-client`: `client.Auto(ctx, client.AutoOptions{Project, Name})` resolves as `sock token` does and returns a `sock-go-sdk` `Config`.

Other languages: call `sock token` for the bearer and use the Connect JSON API. Curl:

```sh
curl -s https://api.joinsock.com/sock.v1.MessagingService/NotifyOwner \
  -H "Authorization: Bearer $(sock token)" -H 'Content-Type: application/json' \
  -d '{"text":"deploy finished"}'
```

## Apps

- Settings gains Agents: "Make enrollment key" (`MintEnrollmentKey`, by confirming the session with a passkey when it is older than 10 minutes, [sign-in confirmation](sign-in-confirmation.md)), the key shown once with a copy button and the line "Put this in your dotfiles as SOCK_ENROLL. It can only ask this phone to pair a machine." A human without a passkey is sent to add one first.
- A pairing push opens a sheet: "Pair a machine?", the host name and OS as reported ("the machine says"), the seen address, how long ago, and "Only approve a machine you just set up." Approve runs `StartApprovePairing`, the platform passkey prompt (Face ID) and `ApprovePairing`; Deny runs `DenyPairing`. The sheet shows `ListPairings` on open too, so a pairing whose push was missed is still answerable.
- Devices lists machine keys and the enrollment key with revoke.

## Domain events

| Name | Emitting aggregate | Emitting transition | Payload | Consumers | Delivery | Boundary | Domain service |
|---|---|---|---|---|---|---|---|
| `PairingRequested` | Pairing | `Start` | `pairing_id` UUID, `human_id` UUID | Messaging push worker: one `PushPairing` outbox row per push-registered endpoint of `human_id`; per row, an APNs alert, `apns-collapse-id` = pairing id, payload `{pairing_id}` only, no host name. APNs responses handled as for message pushes (`410` and bad-token reasons unregister, `429`/`5xx` retry with `Retry-After`, other `4xx` dropped). The worker does not check whether the pairing is still pending, which would read Identity's tables: the app shows "already answered" or "expired" for a push that arrives late | At-least-once through the outbox, written in `Start`'s transaction; no ordering; a replay re-pushes the same collapse id, which replaces the alert | Published, Identity to Messaging | none: the reaction reads `Endpoint` and touches only it |

`DeviceAdded` is not emitted for an enrollment key or a pairing's machine key: neither is an endpoint.

## Data layer

Migration `00047_pairing.sql` (number at build time; `00046` is the latest).

```sql
INSERT INTO identity.device_kinds (name) VALUES ('enrollmentKey');

CREATE UNIQUE INDEX devices_one_enrollment_key_idx
    ON identity.devices (account_id) WHERE kind = 'enrollmentKey';
    -- at most one live enrollment key per human; IssueEnrollmentKey deletes
    -- the old row first in the same transaction

CREATE TABLE identity.pairings (
    id                uuid        PRIMARY KEY,
        -- made by Pairing.Start: it is in the pairing token the same call returns
    human_id          uuid        NOT NULL REFERENCES identity.humans (account_id) ON DELETE CASCADE,
    enrollment_key_id uuid        NOT NULL REFERENCES identity.devices (id) ON DELETE CASCADE,
        -- revoking or replacing the enrollment key ends its pairings
    secret_hash       bytea       NOT NULL UNIQUE CHECK (octet_length(secret_hash) = 32),
    host_name         text        NOT NULL CHECK (char_length(host_name) BETWEEN 1 AND 64),
    os                text        NOT NULL CHECK (os ~ '^[a-z0-9_-]{1,32}$'),
    seen_address      inet        NOT NULL,
    created_at        timestamptz NOT NULL DEFAULT now(),
    expires_at        timestamptz NOT NULL,
    polled_at         timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX pairings_expires_idx ON identity.pairings (expires_at);
    -- serves Start's sweep, DELETE WHERE expires_at < now()
CREATE INDEX pairings_human_idx ON identity.pairings (human_id, created_at);
    -- serves ListPairings and Start's live count
CREATE INDEX pairings_enrollment_key_idx ON identity.pairings (enrollment_key_id);
    -- serves the cascade from identity.devices
-- STORE-ENFORCED (beyond SQL): enrollment_key_id names an enrollmentKey
-- device of human_id; Start writes the row only from such a key

CREATE TABLE identity.pairing_starts (
    human_id   uuid        NOT NULL REFERENCES identity.humans (account_id) ON DELETE CASCADE,
    started_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (human_id, started_at)
);
    -- one row per Start, kept an hour: the 10 an hour count survives the
    -- pairing rows, which Finish deletes. Start deletes rows older than an
    -- hour for the human before counting, under the human's limits lock

CREATE TABLE identity.pairing_approvals (
    pairing_id  uuid        PRIMARY KEY REFERENCES identity.pairings (id) ON DELETE CASCADE,
    passkey_id  uuid        NOT NULL REFERENCES identity.passkeys (id) ON DELETE CASCADE,
        -- the passkey that confirmed. Removing it before Finish withdraws the
        -- approval and the pairing is pending again
    approved_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE identity.pairing_denials (
    pairing_id uuid        PRIMARY KEY REFERENCES identity.pairings (id) ON DELETE CASCADE,
    denied_at  timestamptz NOT NULL DEFAULT now()
);
-- STORE-ENFORCED (beyond SQL): a pairing has an approval or a denial, never
-- both; Approve and Deny lock the pairing row and check both tables first

CREATE TABLE identity.pairing_confirmation_challenges (
    challenge  bytea       PRIMARY KEY CHECK (octet_length(challenge) = 32),
        -- serves Approve's spend, DELETE ... WHERE challenge = $1 AND
        -- pairing_id = $2 AND human_id = $3 RETURNING expires_at
    pairing_id uuid        NOT NULL REFERENCES identity.pairings (id) ON DELETE CASCADE,
    human_id   uuid        NOT NULL REFERENCES identity.humans (account_id) ON DELETE CASCADE,
    expires_at timestamptz NOT NULL
);
CREATE INDEX pairing_confirmation_challenges_pairing_idx
    ON identity.pairing_confirmation_challenges (pairing_id);
    -- serves the cascade from identity.pairings
```

```sql
CREATE TABLE identity.puppet_token_minters (
    token_device_id uuid PRIMARY KEY REFERENCES identity.devices (id) ON DELETE CASCADE,
        -- the puppet token; at most one minter
    machine_key_id  uuid NOT NULL REFERENCES identity.devices (id) ON DELETE CASCADE
);
CREATE INDEX puppet_token_minters_key_idx ON identity.puppet_token_minters (machine_key_id);
    -- serves Device.Revoke of a machine key: DELETE FROM identity.devices WHERE id IN
    -- (SELECT token_device_id FROM identity.puppet_token_minters WHERE machine_key_id = $1),
    -- run before the key's own delete
-- STORE-ENFORCED (beyond SQL): token_device_id names a puppetToken device,
-- machine_key_id a machineKey device of the puppet's owner
```

Tokens minted before this migration have no minter row and survive their key's revocation, as today; the migration does not guess.

Messaging: the outbox stores an `event_type` and a protobuf `payload`. `PairingRequested` is a new `sockevents.v1` event type; its handler writes one `PushPairing` payload per push-registered endpoint, as `MessagePosted`'s writes `PushDevice`. The APNs adapter's push target gains a pairing form beside the message form, which carries a conversation id. No new table.

Normal form: every table is in 5NF. `human_id` on `pairing_confirmation_challenges` repeats the pairing's human so the spend binds the caller in one indexed delete; it is the same value by construction, recorded here as the one deliberate redundancy.

## Threats

| Threat | Mitigation |
|---|---|
| A leaked enrollment key | It can only start pairings: at most 3 live and 10 an hour per human, each a phone prompt the owner can deny. Replacing the key (`MintEnrollmentKey`) or `RevokeDevice` kills it and its pairings |
| An owner approving an attacker's pairing by habit | The sheet shows the seen address, which the attacker cannot choose, and says to approve only a machine just set up; Face ID per approval; the resulting machine key is listed in Devices and revoked per box. Accepted residual: the unattended flow has no code to compare, by design |
| Another holder of the enrollment key collecting this box's machine key | `FinishPairing` needs the pairing token, which only `StartPairing`'s caller got |
| A stolen human session approving pairings | `ApprovePairing` needs a passkey assertion with user verification over a challenge bound to the pairing and the human; `MintEnrollmentKey` needs a session from the last 10 minutes |
| Polling as a denial of service | Paced per pairing; a dead token draws the anonymous bucket |
| The push revealing what is paired | The payload carries the pairing id only; the app fetches the rest |
| A machine key file copied off a box | Acts as that box's agents until revoked; revoking it revokes the puppet tokens it minted too, cached copies included. Accepted for semi-long-lived machines (proof-of-possession keys are later work) |

## Cross-check

| Transition | API | Event | DDL |
|---|---|---|---|
| `Device.IssueEnrollmentKey` | `MintEnrollmentKey` | none: not an endpoint | `identity.devices` delete and insert, partial unique index |
| `Pairing.Start` | `StartPairing` | `PairingRequested` | `identity.pairings`, `identity.pairing_starts` insert |
| `Pairing.BeginConfirmation` | `StartApprovePairing` | none: Identity's own row | `identity.pairing_confirmation_challenges` insert |
| `Pairing.Approve` | `ApprovePairing` | none: the box polls | `identity.pairing_approvals` insert, challenge delete, `identity.passkeys` sign count |
| `Pairing.Deny` | `DenyPairing` | none: the box polls | `identity.pairing_denials` insert |
| `Pairing.Finish`, then `Device.IssueMachineKey` | `FinishPairing` | none: a machine key is not an endpoint | `identity.pairings` delete (cascading), `identity.devices` insert |
| `Pairing` expiry | none: swept by `StartPairing` | none | `identity.pairings` delete |
| `Device.Revoke` of a machine key | `RevokeDevice` | none: puppet tokens are not endpoints | `identity.devices` deletes through `identity.puppet_token_minters` |
| Puppet token minted by a machine key | `CreatePuppet`, `MintPuppetToken` | none, as today | `identity.puppet_token_minters` insert |
| Owner-direct buckets removed | `NotifyOwner`, `Send` rows | none | the buckets' rows are no longer drawn; dropping their storage is left to the builder |
| Ask | none: client-side over `NotifyOwner` and `Subscribe` | `MessagePosted`, as any post | none |

Every caller class reaches at least one RPC: enrollment key (`StartPairing`), pairing box (`FinishPairing`), human (the five above).

## Scope

Contract, hub, `sock-client`, the `sock` binary, `sock-go-sdk` and the apps (iOS for the pairing sheet and push; every app for Settings, Agents and Devices).

## Calls made without the owner

- The enrollment key's file location, read only, so it can live in dotfiles.
- The Go SDK keeps its scope rule; zero config lives in `sock-client`.
- The pairing push does not check whether the pairing is still pending.
- Solicited replies go with the owner-direct buckets.
- Tokens minted before the minter table survive their key's revocation.
- Listeners, `--as-puppet` and `sock-mcp` never pair; they tell the person to run `sock token` once.
- A pairing denial is remembered per enrollment key (a stamp file named by a hash of the key) until the stamp is deleted, so a restarted service never prompts the phone again.
- An open ask waits on a listener's hand-off only, opening no stream, while a listener of the same puppet runs.

## Left to the builder

- Where resolution keeps the pairing token while polling (memory is enough: a restarted `sock token` starts a new pairing).
- How an open ask and a listener on the same box find each other.
- How `IsProjectPuppetName` and `Sweep` recognize the `<dir> <user>@<host>` shape, so a directory puppet is swept when its directory is gone.
- Dropping the owner-direct bucket and solicitation storage in a later migration once no replica uses it.

## Open questions

- A desktop app on Linux or Windows gets no push; it shows pending pairings on open. Whether that is enough for an owner without an iPhone.
- Whether `ask` needs correlation beyond "the owner's next message in the direct" once several agents ask at once. Each project has its own puppet and direct, so asks only collide within one project. Revisit after use.
- A job run from a fresh temporary directory each time makes a new directory puppet per run until `Sweep` erases the old ones; `--name` avoids it.
