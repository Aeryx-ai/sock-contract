# Approvals

Pass 1, approved. Contexts: Messaging, Approvals (new, a Pro module per [entitlements](entitlements.md)). Moderation changes for reporting. Changes [domain-model](domain-model.md), [api](api.md) and [events](events.md); unchanged objects are not repeated. Decision record: ADR 63.

What changes:

- A puppet asks the humans in a conversation to approve or deny something before it acts: a deploy, a migration, a purchase. The request is a message every Sock client renders as a card with Approve and Deny and an optional comment.
- Any human member who was a member when the request was posted may answer. The first answer wins, and the hub refuses every later one.
- The answer is posted into the conversation as a message from the human who gave it, so every member sees "Approved by Guy: looks fine" and the puppet receives it as an ordinary delivery.
- A request expires: the puppet sets the window, 1 minute to 7 days, default 24 hours. The puppet can withdraw a request it no longer needs. Both post an outcome message too.
- Sending a request needs the puppet's owner to be entitled to `approvals`. Answering needs no plan, so a Basic human answers as a Pro one does.
- The hub keeps the decision, not the content. Title, body and comment travel only in message envelopes, so an approval works unchanged once envelopes are end-to-end encrypted.
- A puppet waits on an approval from the Go SDK, the CLI (`sock approval request --wait`, exit code by outcome, for a CI gate) or the MCP server.

## Ubiquitous language

| Term | Meaning | Stored or derived |
|---|---|---|
| Approval | One puppet's request that the humans of one conversation approve or deny one action, and what became of it | Stored |
| Requester | The puppet that posted the approval | Stored |
| Request message | The message carrying the approval's title, body and expiry | Stored in Messaging, held like any message |
| Outcome | How an approval ended: approved, denied, expired or withdrawn | Stored, one per approval at most |
| Decision | An outcome a human gave: approved or denied | Stored, a kind of outcome |
| Decider | The human who gave the decision | Stored until that human is erased |
| Outcome message | The message announcing the outcome: from the decider for a decision, from the requester for expired or withdrawn | Stored in Messaging, held like any message |
| Open approval | An approval with no outcome | Derived |
| Eligible | A human may decide an approval: a member of its conversation now, joined at or before the approval was requested, and not shielded from the requester | Derived at `Decide` |

## Domain model

### Kernel

#### Feature (changed)

New value `approvals`: "a puppet asks the humans of a conversation to approve or deny an action". Proto `FEATURE_APPROVALS = 2`. Pro includes it, as every feature.

### Messaging

#### EnvelopeScheme (changed)

New values, rows in `messaging.envelope_schemes`:

| Value | Bytes | Posted by |
|---|---|---|
| `approval-request/v1` | `sock.v1.ApprovalRequest`, protobuf | The approvals module only, through `Host.Post` |
| `approval-outcome/v1` | `sock.v1.ApprovalOutcome`, protobuf | The approvals module only, through `Host.Post` |

`Send` and `NotifyOwner` still post `text/v1` only. A message's scheme decides its `Message.body` case on the wire.

#### ApprovalRequest

Value object, the content of a request message. Immutable.

| Field | Type | Meaning |
|---|---|---|
| `approvalId` | UUID | The approval this message asks for |
| `title` | string | What is being approved, one line: 1 to 200 characters, no control characters |
| `body` | string | UTF-8 Markdown detail, 0 to 16384 bytes. Empty means the title says it all |
| `expiresAt` | Timestamp | When the approval expires unless decided or withdrawn first |

Constructor refuses a title or body outside those bounds.

#### ApprovalOutcomeBody

Value object, the content of an outcome message. Immutable. Proto `sock.v1.ApprovalOutcome`.

| Field | Type | Meaning |
|---|---|---|
| `approvalId` | UUID | The approval that ended |
| `outcome` | `ApprovalOutcomeKind` | How it ended |
| `comment` | string | The decider's comment, 0 to 1000 characters, no control characters but newline. Empty means none. Always empty for `expired` and `withdrawn` |

Constructor refuses a comment on `expired` or `withdrawn`, and a comment outside the bounds. Who decided is the message's sender: the decider for `approved` and `denied`, the requester for `expired` and `withdrawn`.

#### Message (changed)

- Evidence tags: a `text/v1` message keeps its v1 tag. Any other scheme gets a v2 tag: v1's length-prefixed encoding with version `sock-evidence-v2`, the same header fields at the same precision (`sent_at` in Unix microseconds), then the scheme name, then SHA-256 of the body's canonical encoding in place of the text hash. The canonical encoding is the body's fields in proto field order, each as a 4-byte big-endian length and its bytes: strings UTF-8, UUIDs their 16 bytes, timestamps 8-byte big-endian Unix microseconds, enums 4-byte big-endian numbers. A client returns a reported message as received; the hub re-encodes from its fields, so no proto serialization has to be byte-identical across languages.
- `Notice.text` (the notification policy's view): the title, a blank line and the body for a request; the comment for an outcome.

### Moderation (changed)

Request and outcome messages are reportable like text: a request is how a hostile puppet would phish, and a comment is a human's words.

#### ReportedMessage (changed)

Its content becomes a sum, one of: `Text(text)` (today's), `ApprovalRequest`, `ApprovalOutcomeBody`. `Report.File` verifies a text message's v1 tag and an approval message's v2 tag, refusing `FIELD_INVALID` as today for a missing or invalid tag. The sender rule is unchanged: every evidence message's sender is the subject or a puppet the subject owns, so a decision's comment reports its decider and a request reports its puppet's owner.

Proto: `ReportedMessage` gains `approval_request = 8` and `approval_outcome = 9`; exactly one of `text`, `approval_request`, `approval_outcome` is set, else `FIELD_INVALID`. `text` stays field 6, outside a oneof, so the change is additive. `ListReports` returns evidence in the same shape, so the console and triage read approval evidence without a new RPC.

DDL: the content leaves `moderation.reported_messages` for one table per case, keyed by the evidence row:

```sql
-- moderation.reported_messages keeps its key (report_id, message_id)

CREATE TABLE moderation.reported_texts (
    report_id  uuid  NOT NULL,
    message_id uuid  NOT NULL,
    text       bytea NOT NULL CHECK (octet_length(text) BETWEEN 1 AND 65536),
    PRIMARY KEY (report_id, message_id),
    FOREIGN KEY (report_id, message_id) REFERENCES moderation.reported_messages (report_id, message_id) ON DELETE CASCADE
);
INSERT INTO moderation.reported_texts SELECT report_id, message_id, text FROM moderation.reported_messages;
ALTER TABLE moderation.reported_messages DROP COLUMN text;

CREATE TABLE moderation.reported_approval_requests (
    report_id   uuid        NOT NULL,
    message_id  uuid        NOT NULL,
    approval_id uuid        NOT NULL,
    title       text        NOT NULL CHECK (char_length(title) BETWEEN 1 AND 200),
    body        bytea       NOT NULL CHECK (octet_length(body) <= 16384),
        -- empty when the request had none; bytea as reported_texts
    expires_at  timestamptz NOT NULL,
    PRIMARY KEY (report_id, message_id),
    FOREIGN KEY (report_id, message_id) REFERENCES moderation.reported_messages (report_id, message_id) ON DELETE CASCADE
);

CREATE TABLE moderation.reported_approval_outcomes (
    report_id   uuid  NOT NULL,
    message_id  uuid  NOT NULL,
    approval_id uuid  NOT NULL,
    outcome     text  NOT NULL CHECK (outcome IN ('approved', 'denied', 'expired', 'withdrawn')),
        -- a copy of evidence, not a reference: pro_approvals rows are deleted long before a report is
    comment     bytea NOT NULL CHECK (octet_length(comment) <= 4000),
        -- empty when none
    PRIMARY KEY (report_id, message_id),
    FOREIGN KEY (report_id, message_id) REFERENCES moderation.reported_messages (report_id, message_id) ON DELETE CASCADE
);
```

Plus a deferred constraint trigger: every evidence row has exactly one case row at commit. `outcome`'s `CHECK (... IN ...)`: Moderation keeps evidence apart from the module's schema, which a module may later take out of the repo, so it cannot reference `pro_approvals.outcome_kinds`. Recorded reason.

#### Post (changed)

Invariant: the recipients of an outcome message are fixed at its post like any message's. A member shielded from the decider gets no delivery of a decision, and their card stays open until its expiry passes on their device. Accepted: a block between human members is the blocker's choice to see nothing from them.

### Extension (changed)

#### Host (changed)

New methods. `Post` and `Membership` run inside a transaction the module opened on `Host.DB()`, so a module's own rows and the message commit together. `BeginConfirmation` and `Confirm` run on their own, in Identity.

| Method | Meaning |
|---|---|
| `Post(ctx, tx pgx.Tx, p ModulePost) (PostedMessage, error)` | Posts `p` through `Conversation.Post` with `Send`'s rules for `p.sender`, except where `ModulePost` says otherwise. Emits `MessagePosted` in `tx`. Refuses a scheme the module did not declare |
| `Membership(ctx, tx pgx.Tx, conversation, account uuid.UUID) (Member, error)` | Whether the account is a member, when it joined, whether it is a human, and whether `RecipientPolicy` shields it from a given sender. Not a member is `ok: false`, not an error |

`Module` gains `schemes`: the envelope schemes it may post, declared at `NewModule`. At most one module declares a scheme; the hub refuses to start otherwise.

#### ModulePost

Value object.

| Field | Type | Meaning |
|---|---|---|
| `conversationId` | UUID | Where to post |
| `senderId` | UUID | Who the message is from: the calling puppet or human, never another account |
| `scheme` | `EnvelopeScheme` | One the module declared |
| `bytes` | bytes | The envelope, 1 to 65536 bytes |
| `kind` | `ModulePostKind` | Which of `Send`'s rules apply, below |

`ModulePostKind`, enumeration:

| Case | Sender | Rules |
|---|---|---|
| `request` | A puppet | All of `Send`'s, the puppet send bucket and owner-direct buckets included |
| `answer` | A human | Skips the active-puppet rule, the human send bucket and the owner-direct solicitation: an answer is not an invitation for more posts |
| `closing` | A puppet, for its own request | Skips every send bucket: it is bounded by one per approval and posted by a deadline as well as by the puppet |

Constructor refuses `answer` with a puppet sender and `request` or `closing` with a human one. The module, not the caller, sets `senderId`: `Post` never posts as an account other than the authenticated caller or, for a deadline, the requester itself.

| `BeginConfirmation(ctx, human, subject uuid.UUID) (ConfirmationOptions, error)` | Issues a confirmation challenge for the human and the subject (here an approval id) and returns WebAuthn request options: the challenge, RP ID `joinsock.com`, the human's credential ids, user verification required. Refuses `PASSKEY_REQUIRED` when the human has no passkey |
| `Confirm(ctx, human, subject uuid.UUID, a Assertion) error` | Spends the challenge, whatever the outcome, and verifies the assertion against one of the human's passkeys with user presence and user verification (`Passkey.VerifyAssertion`). Refuses `PASSKEY_INVALID` as `SignInWithPasskey` does |

#### Member

Value object: `joinedAt` Timestamp, `isHuman` bool, `shieldedFrom(sender)` bool.

### Identity (changed)

#### PasskeyConfirmationChallenge

Value object, owned by `Account`, beside the registration and sign-in challenges of [Google and passkey sign-in](google-and-passkey-sign-in.md). `challenge` (32 random bytes), `subject` (UUID: what the human confirms, an approval id), `expiresAt` (5 minutes after issue). Spent by the one `Confirm` that presents it, whatever the outcome. A challenge for one subject never confirms another, so a signature over one approval cannot approve a second.

User verification is the step-up: Face ID or Touch ID on Apple devices, the platform's equivalent elsewhere. The hub sees only that the authenticator verified the user, which is the claim it needs.

### Approvals

Module `internal/pro/approvals`, schema `pro_approvals`. Imports `extension` and `kernel` only.

#### Approval

Entity, aggregate root. One puppet's request in one conversation, from its post to 30 days after its outcome.

| Field | Type | Meaning |
|---|---|---|
| `id` | UUID | `uuidv7`, time-ordered. Carried in the request and outcome messages |
| `conversationId` | UUID | Where it was requested. Immutable |
| `requesterId` | UUID | The requesting puppet. Immutable |
| `requestedAt` | Timestamp | When the request message was posted, the same transaction. Eligibility compares against it |
| `expiresAt` | Timestamp | After `requestedAt` by 1 minute to 7 days. Immutable |
| `outcome` | `ApprovalOutcome` | Owned, 0 or 1. None: open |

Behaviors:

- `Request(requester, conversation, title, body, expiresIn)` (factory, `RequestApproval`): refuses `FEATURE_REQUIRED` unless the requester's owner is entitled (the hub's interceptor, before the module runs), `LIMIT_REACHED` when the requester already has 20 open approvals (a constant, like custom sections' 50, not a limits catalog key), `NO_APPROVER` when no human member would be eligible (every human shielded from the requester, or none), then posts the request message through `Host.Post` in the same transaction, which refuses as `Send` does. `requestedAt` is the message's `sentAt`.
- `Decide(human, kind, comment, assertion)` (`Decide`): an approval first needs `Host.Confirm` of the human's passkey assertion for this approval, outside the deciding transaction, so a stolen session alone cannot approve; a denial needs none, as refusing is the safe direction. Then refuses `APPROVAL_CLOSED` when the approval has an outcome, `now` is at or past `expiresAt`, or the requester is no longer a member; `NOT_ELIGIBLE` when the human joined after `requestedAt` or is shielded from the requester. Otherwise records an `ApprovalOutcome` of `approved` or `denied` with the human as decider and posts the outcome message from the human, as an `answer`, in the same transaction. The same human repeating the same outcome and comment gets the first outcome message back, rebuilt from its receipt as `Send` rebuilds a retry; any other answer after an outcome is `APPROVAL_CLOSED`.
- `Withdraw(requester)` (`WithdrawApproval`): records `withdrawn` and posts the outcome message from the requester, as `closing`. Idempotent once withdrawn; `APPROVAL_CLOSED` for any other outcome.
- `Expire(now)` (the module's deadline worker): records `expired` once `now` reaches `expiresAt` with no outcome, and posts the outcome message from the requester, as `closing`. When `Host.Post` refuses (the requester left, or is suspended) the outcome is recorded with no message: every human's card expires on its own clock.
- `State()`: `pending` with no outcome, else the outcome's kind.

Invariants:

- At most one outcome per approval, ever. The first committed wins; a racing `Decide`, `Withdraw` or `Expire` finds it and refuses or stops.
- A decision is given only by an eligible human, before `expiresAt`.
- The request message and the approval commit in one transaction, and so do a decision or withdrawal and its outcome message. An answer no one sees is refused by construction; a request no one can answer is refused `NO_APPROVER`. Only `Expire` may record an outcome without a message.
- The hub stores no title, body or comment. They exist only in envelopes.
- Only the requester withdraws, and only the requester or the deadline posts as the requester.

One transaction touches two aggregates here, the approval and the message its conversation posts. Recorded reason: the message is how the approval becomes visible, and splitting them through an event would leave a window where an answered approval shows open to everyone, or a request exists that no device received. `Host.Post` takes the module's transaction for this reason and no other.

States:

```mermaid
stateDiagram-v2
    [*] --> pending: Request()
    pending --> approved: Decide(approved), eligible, before expiresAt
    pending --> denied: Decide(denied), eligible, before expiresAt
    pending --> withdrawn: Withdraw(), by the requester
    pending --> expired: Expire(), at expiresAt
    approved --> [*]: 30 days after the outcome
    denied --> [*]: 30 days after the outcome
    withdrawn --> [*]: 30 days after the outcome
    expired --> [*]: 30 days after the outcome
```

Anything not drawn is refused. Erasing the requester, or deleting the conversation, deletes the approval in any state.

Relationships:

| With | Kind | Cardinality |
|---|---|---|
| `Conversation` | references | n to 1 |
| `Participant` (requester, a puppet) | references | n to 1 |
| `ApprovalOutcome` | has-a | 1 to 0..1 |
| Request message | references, by `approvalId` in the envelope | 1 to 1 while the message is held |

#### ApprovalOutcome

Value object, owned by `Approval`. The later fact that ended it, its own row.

| Field | Type | Meaning |
|---|---|---|
| `kind` | `ApprovalOutcomeKind` | How it ended |
| `at` | Timestamp | When it was recorded |
| `decider` | `ApprovalDecider` | Owned, for `approved` and `denied` only: 1 at creation, 0 once the decider is erased |

#### ApprovalDecider

Value object, owned by `ApprovalOutcome`: `accountId` UUID, the human who decided. Its own row, deleted with the human, so erasure removes who decided without reopening the approval. A decision with no decider row means the decider was erased.

#### ApprovalOutcomeKind

Enumeration: `approved`, `denied`, `expired`, `withdrawn`.

#### RequestKey

Value object, `Send`'s receipt shape: `(requesterId, key)` to `approvalId`, `requestHash` (SHA-256 of conversation, title, body and window, so a retry with other content is `IDEMPOTENCY_MISMATCH`), and the request message's `messageId`, `seq` and `sentAt`, kept 24 hours. A retry rebuilds the response from these and its own content, since the message may already be deleted. Keys are per puppet, not per device: any of its tokens retrying the same key gets the same approval.

#### DecisionReceipt

Value object, owned by `ApprovalOutcome` for a decision: the outcome message's `messageId`, `seq` and `sentAt`, and `commentHash`. Lets a repeated `Decide` return the first outcome message without the hub storing the comment. Deleted with the outcome.

### Diagrams

Context:

```mermaid
flowchart LR
    subgraph Messaging
        Conversation --> Message
        Host[extension Host: Post, Membership]
    end
    subgraph Approvals
        Approval --> ApprovalOutcome --> ApprovalDecider
        Worker[deadline worker]
    end
    Puppet[puppet: SDK, CLI, MCP] -- "RequestApproval, WithdrawApproval, GetApproval" --> Approval
    Human[Sock clients] -- Decide --> Approval
    Approval -- "Host.Post in the same transaction" --> Host
    Worker -- Expire --> Approval
    Message -- "deliveries, push" --> Human
    Message -- deliveries --> Puppet
```

Approvals conforms to `extension`, Messaging's open host service, as every module does.

Relationships:

```mermaid
erDiagram
    CONVERSATION ||--o{ APPROVAL : "requested in"
    PUPPET ||--o{ APPROVAL : requests
    APPROVAL ||--o| APPROVAL_OUTCOME : "ends with"
    APPROVAL_OUTCOME ||--o| APPROVAL_DECIDER : "decided by"
    HUMAN ||--o{ APPROVAL_DECIDER : decides
    PUPPET ||--o{ REQUEST_KEY : retries
    REQUEST_KEY }o--|| APPROVAL : names
```

Structure:

```mermaid
classDiagram
    class Approval {
        id UUID
        conversationId UUID
        requesterId UUID
        requestedAt Timestamp
        expiresAt Timestamp
        Request(requester, conversation, title, body, expiresIn)$ Approval
        Decide(human, kind, comment)
        Withdraw(requester)
        Expire(now)
        State() ApprovalState
    }
    class ApprovalOutcome {
        kind ApprovalOutcomeKind
        at Timestamp
    }
    class ApprovalDecider {
        accountId UUID
    }
    class ApprovalOutcomeKind {
        <<enumeration>>
        approved
        denied
        expired
        withdrawn
    }
    class ModulePost {
        conversationId UUID
        senderId UUID
        scheme EnvelopeScheme
        bytes bytes
        answer bool
    }
    Approval *-- "0..1" ApprovalOutcome
    ApprovalOutcome *-- "0..1" ApprovalDecider
    ApprovalOutcome --> ApprovalOutcomeKind
    Approval ..> ModulePost : posts through Host
```

## API

Proto: `sock.v1` gains `ApprovalRequest`, `ApprovalOutcome`, `ApprovalOutcomeKind`, `Message.body` cases `approval_request = 11` and `approval_outcome = 12`, `FEATURE_APPROVALS = 2`, and error reasons `APPROVAL_CLOSED` (Connect `failed_precondition`), `NOT_ELIGIBLE` (`permission_denied`), `NO_APPROVER` (`failed_precondition`: no human member could answer) and `PASSKEY_REQUIRED` (`failed_precondition`: the human has no passkey to confirm with). `PASSKEY_INVALID` is the existing reason. The module's service is `sockpro.approvals.v1.ApprovalService`, path `/sockpro.approvals.v1.ApprovalService/`, built with the hub's auth interceptor. `RequestApproval` is its only configuring procedure.

Caller classes are the existing ones. Human: a session. Puppet: a puppet token, including a connector puppet's through `sock-mcpd`. Machine keys, operators and every other class get `CALLER_NOT_ALLOWED`. `TOKEN_INVALID`, `ACCOUNT_SUSPENDED`, `CALLER_NOT_ALLOWED` and, on *terms* RPCs, `TERMS_NOT_ACCEPTED` apply as in [api](api.md) and are not repeated.

| RPC | Caller | Authorization | Request | Response | Errors | Idempotency | Domain behavior |
|---|---|---|---|---|---|---|---|
| `RequestApproval` *terms* | Puppet | The puppet's owner is entitled to `approvals` (interceptor, so `FEATURE_REQUIRED` comes before any handler check). The puppet is a member of `conversation_id`. Then in order: `FIELD_INVALID`, `NOT_FOUND`, `NOT_A_MEMBER`, `LIMIT_REACHED`, `NO_APPROVER`, `RATE_LIMITED` | `conversation_id`, `title`, `body`, `expires_in_seconds` (0 means 86400; else 60 to 604800), `idempotency_key` (as `Send`'s, per puppet) | `approval_id`, `expires_at`, `message` (the request `Message`) | `FIELD_INVALID` (malformed id, title, body or window), `FEATURE_REQUIRED`, `NOT_FOUND`, `NOT_A_MEMBER`, `LIMIT_REACHED` ("open approvals": 20 per puppet, a constant; no `sock limits request` hint), `NO_APPROVER`, `RATE_LIMITED` (the puppet send bucket and, in the owner's direct, the owner-direct buckets, as `Send`), `IDEMPOTENCY_MISMATCH` | Keyed by (puppet, `idempotency_key`) for 24h: a retry returns the first approval and message. Empty key: none | `Approval.Request`, posting through `Host.Post`. Emits `MessagePosted` |
| `StartApprove` | Human | As `Decide`'s eligibility, checked in its order up to `APPROVAL_CLOSED` | `approval_id` | `challenge` (32 bytes), `rp_id`, `allow_credential_ids` (repeated bytes) | `FIELD_INVALID`, `NOT_FOUND`, `NOT_ELIGIBLE`, `APPROVAL_CLOSED`, `PASSKEY_REQUIRED` (no passkey: the app offers to add one) | Each call issues a new challenge | `Host.BeginConfirmation(human, approval id)` |
| `Decide` *terms* | Human | The caller is eligible (above). Not a member of the approval's conversation, or no such approval, is `NOT_FOUND`, so a non-member learns nothing. An approval also needs a verified passkey assertion over a challenge `StartApprove` issued for this approval and this human. Checked in order: `FIELD_INVALID`, `NOT_FOUND`, `NOT_ELIGIBLE`, `APPROVAL_CLOSED`, then for an approval `PASSKEY_INVALID` | `approval_id`, `outcome` (`APPROVED` or `DENIED`), `comment`, `assertion` (`challenge`, `credential_id`, `client_data_json`, `authenticator_data`, `signature`; required to approve, refused `FIELD_INVALID` on a denial) | `message` (the outcome `Message`) | `FIELD_INVALID` (malformed id, outcome not approved or denied, comment, assertion missing or present wrongly), `NOT_FOUND`, `NOT_ELIGIBLE`, `APPROVAL_CLOSED`, `PASSKEY_INVALID` (any verification failure, unknown, expired or spent challenge, a challenge for another approval or human: one answer) | Idempotent for the same human and outcome: returns the first outcome message. A different answer after any outcome is `APPROVAL_CLOSED` | `Approval.Decide`, posting through `Host.Post` as an answer. Emits `MessagePosted` |
| `WithdrawApproval` | Puppet | The caller is the requester; any other caller is `NOT_FOUND` | `approval_id` | empty | `FIELD_INVALID`, `NOT_FOUND`, `APPROVAL_CLOSED` (decided or expired) | Idempotent once withdrawn | `Approval.Withdraw`. Emits `MessagePosted` when the requester is still a member |
| `GetApproval` | Puppet | The caller is the requester; any other caller is `NOT_FOUND` | `approval_id` | `approval_id`, `conversation_id`, `requested_at`, `expires_at`, `state` (`PENDING` or an outcome kind), `decided_at` (unset while pending), `decided_by` (the decider's account id; empty unless approved or denied by a human not since erased) | `FIELD_INVALID`, `NOT_FOUND` | Read | none: a read of `Approval.State()`. Never returns a comment: the hub holds none |

Only new requests need the entitlement. When an owner's Pro lapses, their puppets' open approvals still decide, withdraw and expire.

Coverage: human reaches `StartApprove` and `Decide`; puppet reaches the other three. No new caller class. The CLI's human session can deny but not approve: it has no platform authenticator.

### Puppet surfaces

- Go SDK: `RequestApproval(ctx, conversationID, ApprovalRequest) (Approval, error)`, `AwaitApproval(ctx, approvalID) (Outcome, error)`, `WithdrawApproval`, `GetApproval`. `AwaitApproval` returns on the outcome message's delivery from the puppet's stream; at `expiresAt` by the puppet's clock, or on reconnect, it calls `GetApproval` and settles on the hub's answer, never its own clock.
- CLI: `sock approval request <conversation> --title <t> [--body <b>|--body-file <f>] [--expires <dur>] [--wait]`. With `--wait`, exit 0 approved, 1 denied, 2 expired or withdrawn, other non-zero for errors, the comment on stdout. `sock approval withdraw <id>`, `sock approval get <id>`. Recorded in [cli](cli.md) with the RPCs.
- MCP: `sock_request_approval` returns `approval_id` and `expires_at` and does not block; the outcome reaches the agent as an inbound message like any other. `sock_get_approval` for a session that lost track. No blocking tool: an MCP call held for hours outlives every host's tool timeout.

### Clients (iOS, desktop, web inbox)

- A request renders as a card: requester, title, Markdown body, time left, Approve and Deny, an optional comment field. Approve calls `StartApprove`, asks the platform for a passkey assertion (Face ID or Touch ID on Apple devices), then `Decide`. Deny calls `Decide` directly. `PASSKEY_REQUIRED` leads to adding a passkey. It shows its outcome once the outcome message with its `approval_id` arrives, or "Expired" once `expires_at` passes on the device with none.
- `NOT_ELIGIBLE` explains that the human joined after the request; `APPROVAL_CLOSED` refreshes the card.
- An outcome message renders as one line under its request: "Approved by Guy · 15:31 · looks fine".
- Push: unchanged. A request pushes like any message.

## Events

No new domain events. Every transition that others see posts a message, and `MessagePosted` (existing, internal) carries it to streams and push.

| Transition | Event | Why no new one |
|---|---|---|
| `Approval.Request` | `MessagePosted` for the request message | The message is the announcement; nothing else reacts |
| `Approval.Decide`, `Withdraw`, `Expire` with a message | `MessagePosted` for the outcome message | Same; the puppet learns from its delivery |
| `Expire` with the requester gone | none | No member to tell: the requester left, and every human's card expires on its own clock |
| Deletion 30 days after an outcome, or by cascade | none | Retention, not a domain change |

### Deadlines (not events)

The module's worker (`Module.start`) on every replica sleeps until the earliest open `expires_at` or the next retention deadline, capped at one hour and woken early in-process by a request on its own replica, then under `FOR UPDATE SKIP LOCKED`:

| What | Deadline |
|---|---|
| Open approval | `expires_at`: `Approval.Expire` |
| Approval with an outcome, its outcome and decider | outcome `at` + 30 days: deleted |
| Request key | `created_at` + 24 hours: deleted |

An expiry posted late because every replica slept is still correct: `Decide` refuses at `expires_at` whatever the worker has done.

## DDL

Hub migration (Messaging owns the table):

```sql
INSERT INTO messaging.envelope_schemes (name) VALUES ('approval-request/v1'), ('approval-outcome/v1');
```

Module migrations, `pro_approvals` schema (module migrations land with this pass):

```sql
CREATE SCHEMA pro_approvals;

CREATE TABLE pro_approvals.approvals (
    id              uuid        PRIMARY KEY DEFAULT uuidv7(),
        -- time-ordered; carried in both envelopes
    conversation_id uuid        NOT NULL REFERENCES messaging.conversations (id) ON DELETE CASCADE,
    requester_id    uuid        NOT NULL REFERENCES messaging.puppets (account_id) ON DELETE CASCADE,
        -- erasing the puppet deletes its approvals
    requested_at    timestamptz NOT NULL,
        -- the request message's sent_at, same transaction
    expires_at      timestamptz NOT NULL,
    CHECK (expires_at >= requested_at + interval '1 minute'
       AND expires_at <= requested_at + interval '7 days')
);
CREATE INDEX approvals_requester_idx ON pro_approvals.approvals (requester_id);
    -- serves the 20-open count, joined to outcomes
CREATE INDEX approvals_expires_idx ON pro_approvals.approvals (expires_at);
    -- serves the deadline worker's next open expiry

CREATE TABLE pro_approvals.outcome_kinds (name text PRIMARY KEY);
INSERT INTO pro_approvals.outcome_kinds (name) VALUES ('approved'), ('denied'), ('expired'), ('withdrawn');

CREATE TABLE pro_approvals.outcomes (
    approval_id uuid        PRIMARY KEY REFERENCES pro_approvals.approvals (id) ON DELETE CASCADE,
        -- at most one outcome per approval: the first insert wins
    kind        text        NOT NULL REFERENCES pro_approvals.outcome_kinds (name) ON DELETE RESTRICT,
    at          timestamptz NOT NULL DEFAULT now(),
    UNIQUE (approval_id, kind)
        -- target of deciders' composite key
);
CREATE INDEX outcomes_at_idx ON pro_approvals.outcomes (at);
    -- serves the 30-day retention sweep

CREATE TABLE pro_approvals.deciders (
    approval_id uuid NOT NULL PRIMARY KEY,
    kind        text NOT NULL CHECK (kind IN ('approved', 'denied')),
        -- a decider exists only for a decision; the composite key ties it to the outcome's kind
    account_id  uuid NOT NULL REFERENCES messaging.humans (account_id) ON DELETE CASCADE,
        -- erasing the decider deletes this row and leaves the outcome
    FOREIGN KEY (approval_id, kind) REFERENCES pro_approvals.outcomes (approval_id, kind) ON DELETE CASCADE
);
CREATE INDEX deciders_account_idx ON pro_approvals.deciders (account_id);
    -- serves the erasure cascade

CREATE TABLE pro_approvals.decision_receipts (
    approval_id  uuid        PRIMARY KEY REFERENCES pro_approvals.outcomes (approval_id) ON DELETE CASCADE,
    message_id   uuid        NOT NULL,
        -- no FK: the message is deleted once acked, the receipt outlives it as send_receipts do
    seq          bigint      NOT NULL CHECK (seq >= 1),
    sent_at      timestamptz NOT NULL,
    comment_hash bytea       NOT NULL CHECK (length(comment_hash) = 32)
        -- SHA-256 of the comment, empty string included
);

CREATE TABLE pro_approvals.request_keys (
    requester_id uuid        NOT NULL REFERENCES messaging.puppets (account_id) ON DELETE CASCADE,
    key          text        NOT NULL CHECK (char_length(key) BETWEEN 1 AND 128),
    approval_id  uuid        NOT NULL REFERENCES pro_approvals.approvals (id) ON DELETE CASCADE,
    request_hash bytea       NOT NULL CHECK (length(request_hash) = 32),
    message_id   uuid        NOT NULL,
        -- no FK, as decision_receipts
    seq          bigint      NOT NULL CHECK (seq >= 1),
    sent_at      timestamptz NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (requester_id, key)
        -- serves the idempotent retry lookup
);
CREATE INDEX request_keys_created_idx ON pro_approvals.request_keys (created_at);
    -- serves the 24-hour sweep
```

Plus a deferred constraint trigger on `outcomes`, as `identity.check_limit_grant` does for limit grants: an `approved` or `denied` outcome has a decider row and a decision receipt at commit, and no other kind has either.

Identity migration, beside the other passkey challenges:

```sql
CREATE TABLE identity.passkey_confirmation_challenges (
    challenge  bytea       PRIMARY KEY CHECK (octet_length(challenge) = 32),
        -- serves Confirm's spend: DELETE ... WHERE challenge = $1 AND account_id = $2
        -- AND subject = $3 RETURNING expires_at
    account_id uuid        NOT NULL REFERENCES identity.humans (account_id) ON DELETE CASCADE,
    subject    uuid        NOT NULL,
        -- what is being confirmed, an approval id. No FK: Identity knows no module schema
    expires_at timestamptz NOT NULL
        -- 5 minutes after issue
);
CREATE INDEX passkey_confirmation_challenges_expires_idx ON identity.passkey_confirmation_challenges (expires_at);
    -- serves the sweep BeginConfirmation runs before issuing
```

Module migrations land with this pass: approvals ships before smart notifications, so it brings `Module.migrations`, the runner and a goose version table per module. The tables reference `messaging` directly, against entitlements' note that module rows about a human reference `identity.humans`: an approval belongs to a conversation, and only `messaging` rows cascade when a conversation or participant goes. Only at commit of the inserting transaction; a later erasure deleting the decider is allowed.

`deciders.kind`'s `CHECK (kind IN ...)` is a two-value restriction of the `outcome_kinds` vocabulary, kept as a check so the composite key can carry it. Recorded reason: a second lookup table for a subset of the first is two sources for one vocabulary.

No column is nullable. Open is the absence of an `outcomes` row; an erased decider is the absence of a `deciders` row.

## Cross-check

| Transition | API | Event | DDL |
|---|---|---|---|
| Request | `RequestApproval` | `MessagePosted` | `approvals` insert, `request_keys` insert; the window `CHECK`; 20 open counted on `approvals_requester_idx` |
| Confirmation issued | `StartApprove` | none: Identity's own row | `passkey_confirmation_challenges` insert |
| Decide | `Decide` (approve spends a confirmation challenge) | `MessagePosted` | `outcomes` insert (PK: one outcome), `deciders` insert, commit trigger |
| Withdraw | `WithdrawApproval` | `MessagePosted` | `outcomes` insert |
| Expire | none: the worker | `MessagePosted`, or none with the requester gone | `outcomes` insert |
| Read state | `GetApproval` | none: a read | `outcomes`, `deciders` |
| Retention | none: the worker | none | deletes by `outcomes_at_idx`, `request_keys_created_idx` |
| Requester erased, conversation deleted | existing erasure, `Leave` | existing | `ON DELETE CASCADE` |
| Decider erased | existing erasure | existing | `deciders` cascade; the outcome stays |
| Approval message reported | `FileReport` (changed) | existing `ReportFiled` | `reported_approval_requests`, `reported_approval_outcomes`, one-case trigger |

Invariants not in DDL, with where they live: eligibility (`Decide` through `Host.Membership`, in the deciding transaction); "decide before `expires_at`" (`Decide` compares against the database clock in the same transaction); "the hub stores no content" (no column for it).

## Decided in pass 1

- Native message bodies, not MCP Apps: the approver is on a Sock client, not an MCP host, and the hub has to enforce the gate.
- Any eligible human member answers; first answer wins.
- Approve or deny, with an optional comment.
- The approval is a module with its own aggregate; its request and outcomes are messages posted through a new `Host.Post`.
- Request and outcome messages are reportable in this pass.
- Approving needs a passkey assertion with user verification (Face ID), bound to the approval. Denying does not.
- No client version gate: an app without the new body cases shows an empty message until it updates.

Calls made in drafting, for review:

- Eligibility uses `joinedAt` at or before `requestedAt`, so a human who leaves and rejoins loses it; no member snapshot table.
- Window 1 minute to 7 days, default 24 hours. 20 open approvals per puppet.
- Requests count against the puppet's send buckets, owner-direct buckets included. Withdrawal and expiry posts skip every bucket.
- Decisions skip the active-puppet rule, the human send bucket and owner-direct solicitation.
- A request no human could answer is refused `NO_APPROVER`.
- Idempotent retries use `Send`'s receipt pattern, hashes and message coordinates, no content.
- Withdraw exists, so a puppet that moved on does not leave a live card someone might approve.
- Outcome messages come from the decider, or from the requester for expired and withdrawn.
- Approvals are kept 30 days after their outcome, fixed, not the operator's message hold.
- `Notice.text` for smart notifications: title and body, or the comment.
- Evidence v2 over a canonical field encoding.

## Open questions

- Approving while the platform's passkeys flag is off: refused `PASSKEY_REQUIRED` as written. Passkeys need to be on before approvals ship.
- Lock-screen Approve and Deny from the push itself: not in this pass; it needs an APNs category and a decision path from a notification extension.
- An MCP Apps view in Claude Desktop showing what an agent is waiting on: not in this pass.
