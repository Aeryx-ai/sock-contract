# sock CLI command contract

Pass 1. Every human RPC in [api](api.md) has a `sock` command; this file is the contract the `cli` repo builds against. Request rules, errors and authorization are the RPC's, in [api](api.md); this file holds only the command shape.

## Conventions

- Credentials, URL and precedence as today: `--url`, `--token`, `SOCK_URL`, `SOCK_TOKEN`, then `config.toml`, then `https://api.joinsock.com`. `sock login` is the only command that runs with no token; it writes one.
- Output: one line of text per item by default; with `--json`, one `protojson` object per line of the response message (or per item for lists), using protojson's default lowerCamel JSON names (the names the puppet `--json` output always used). Errors go to stderr with a non-zero exit, rewritten from `ErrorReason` into an instruction (`TOKEN_INVALID`: "run sock login"; `TERMS_NOT_ACCEPTED`: "run sock terms accept").
- An `<account>` argument is an account id, or `@handle`, which the CLI resolves with `LookupHandle` first (humans only).
- Tokens are printed only by the commands that mint them, alone on stdout, so they pipe; everything else those commands say goes to stderr. A session token is never printed: login writes it to the config file.
- Destructive commands (`erase`) ask on a terminal; off a terminal they need the confirmation flag shown.
- `login` and `register`: refuse when the config file already holds a token, and warn when `SOCK_TOKEN` is set; `--port` must be 1024 to 65535; `sock login` runs no listener: it polls the hub for 10 minutes at the interval the hub names, then gives up ([terminal sign-in](terminal-sign-in.md)). The session token goes to the config file (`0600`, directory `0700`, written by rename, `url` kept), never to stdout.
- `logout` refuses a puppet token locally, and keeps the token when the server is unreachable.
- Unary calls retry transient failures with the existing retrier; `send` keeps one idempotency key across retries.

## Session

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock login` | `StartTerminalSignIn`, then `FinishTerminalSignIn` at the interval the hub names until a result or the sign-in's expiry; for a new person `GetRegistrationPolicy` and `RegisterWithEmail` with the ticket ([terminal sign-in](terminal-sign-in.md)) | `--label <text>` (default `sock CLI on <hostname>`, cut to 64), `--no-browser` (do not try to open one). Registration off a terminal: `--handle`, `--name`, `--accept-terms <version>` and, under `invite_only`, `--invite <code>`; on a terminal each is prompted for when not given | Stderr: the page to open on any device, the code `XXXX-XXXX` on its own line, whether a browser opened, `sign-in received`. Stdout: `signed in as @<handle> on device <id>`; json: `Session` with `token` cleared. Timed out or `TERMINAL_SIGN_IN_INVALID`: "sign-in timed out; run sock login again". `NOT_REGISTERED` or `EMAIL_CODE_INVALID`: "no sock account for that sign-in; sign in with Google, Apple or an emailed code to create one" |
| `sock register` | none | | Removed: "sock register is gone: sock login creates an account when you have none", exit non-zero |
| `sock logout` | `SignOut` | none | `signed out`. Removes the token from the config file on success or `TOKEN_INVALID` |
| `sock whoami` | `GetMe` | none (exists) | Account line; for a human also `terms accepted <v>, current <v>`; json: `GetMeResponse` |
| `sock terms` | `GetMe` | none | `accepted <v>, current <v>` and the terms URL |
| `sock terms accept <version>` | `AcceptTerms` | version | `accepted terms <version>` |
| `sock subscribe` | `StartCheckout` | `--yearly` (`PRO_PLAN_YEARLY`; default `PRO_PLAN_MONTHLY`) | Opens the Checkout `url` in the browser; json: `StartCheckoutResponse` |
| `sock billing` | `OpenBillingPortal` | none | Opens the portal `url` in the browser; json: `OpenBillingPortalResponse` |
| `sock limits` | `GetMe`, `ListMyLimitRequests` | none | The effective limits, then each request: `<key> <requested> <state>`, with `granted <n>` when approved; json: `PlanLimits` then `LimitRequest` per line |
| `sock limits request <key> <value>` | `RequestLimitIncrease` | `--reason` (required, 1 to 500 characters); key `puppets`, `group-members` or `puppet-sends` | `requested <key> <value>, pending`; json: `LimitRequest` |

## Profile and accounts

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock name set <display name>` | `UpdateDisplayName` | display name (also for puppet tokens) | Account line |
| `sock handle set <handle>` | `ChangeHandle` | handle | Account line |
| `sock accounts get <id>...` | `GetAccounts` | 1 to 100 ids | One account line each |
| `sock accounts lookup <handle>` | `LookupHandle` | handle, with or without `@` | Account line |

## Devices and puppets

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock devices` | `ListDevices` | none | `<id>  <kind>  <label>  created <local time>` (`session` or `machine-key`), the calling device marked `(this)`; json: `Device` per line |
| `sock devices revoke <device id>` | `RevokeDevice` | a device of the caller or of a puppet the caller owns (this is also how a puppet token is revoked) | `revoked <id>` |
| `sock machine-key create` | `MintMachineKey` | `--label <text>` (default the short hostname, cut to 64) | Token on stdout, device id on stderr; json: `MintMachineKeyResponse`. Revoked with `sock devices revoke`. A session older than 10 minutes is `RECENT_SIGN_IN_REQUIRED`: sign in again and retry |
| `sock puppets` | `ListPuppets` | none | Per puppet its account line, then its devices indented; json: `PuppetWithDevices` per line |
| `sock puppets create <name>` | `CreatePuppet` | name; `--token-label <text>` (required) | Token on stdout; puppet account line and device id on stderr; json: `CreatePuppetResponse` on stdout |
| `sock puppets token <puppet id>` | `MintPuppetToken` | puppet id; `--label <text>` (required) | Token on stdout, device id on stderr; json: `MintPuppetTokenResponse` |
| `sock puppets erase <puppet id>` | `ErasePuppet` | puppet id; `--yes` off a terminal | `erased <id>` |
| `sock puppets archive <puppet id>` | `ArchivePuppet` | puppet id | `archived <id>`; json: `ArchivePuppetResponse` |
| `sock puppets unarchive <puppet id>` | `UnarchivePuppet` | puppet id | `unarchived <id>` |
| `sock puppets prune` | `ListPuppets`, `ErasePuppet` | `--yes` off a terminal (on one, type `yes`); `--with-tokens` to include puppets holding live devices. Needs a session token | Erases project puppets named `<project> on <host>` that are not system or connector puppets and not listed by the config file's machine key on this server; lists candidates and erases nothing without confirmation. `erased <id>` per puppet; one failure does not stop the rest |

## Conversations and messages

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock conversations` | `ListConversations` | none (exists) | Conversation line each |
| `sock conversations direct <account>` | `CreateDirect` | an own puppet or the support puppet | Conversation line |
| `sock conversations group [<account>...]` | `CreateGroup` | 0 to 19 accounts | Conversation line |
| `sock conversations add <conversation id> <account>` | `AddMember` | | Conversation line |
| `sock conversations remove <conversation id> <account>` | `RemoveMember` | an own puppet | Conversation line |
| `sock conversations leave <conversation id>` | `Leave` | (also for puppet tokens) | `left <id>` |
| `sock send --conversation <id> [text...]` | `Send` | text or stdin (exists). A human must pass `--conversation`: without it `send` calls `NotifyOwner`, which is for puppets | Message line |
| `sock listen [--exec <cmd>]` | `Subscribe`, `Ack` | (exists); `--project <dir>` and `--name <name>`: as the project puppet `sock token` resolves, never pairing | Message lines |
| `sock fetch [--no-ack]` | `FetchPending`, `Ack` | (exists) | Message lines |
| `sock ack <message id>...` | `Ack` | 1 to 500 ids | nothing |
| `sock activity <conversation id> working\|idle` | `SetActivity` | state; also for puppet tokens, which is how a runner shows its agent working. `working` is held 30 s: call it again every 10 s | `working until <local time>` or `idle` |

## Safety and data

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock block <account>` | `BlockAccount` | | `blocked <id>` |
| `sock unblock <account>` | `UnblockAccount` | | `unblocked <id>` |
| `sock blocks` | `ListBlockedAccounts` | none | `<account id>  blocked <local time>`; json: `BlockedAccount` per line |
| `sock report <account>` | `FileReport` | `--reason spam\|harassment\|hate\|sexual-content\|violence\|self-harm\|impersonation\|other` (required), `--note <text>`, `--evidence <file>`: JSON lines of `Message` exactly as `sock fetch --json` or `sock listen --json` printed them, `evidence_tag` included, 0 to 20 | `filed report <id>` |
| `sock export` | `ExportIdentityData`, `ExportMessagingData` | none | Always JSON, one object `{"identity": ExportIdentityDataResponse, "messaging": ExportMessagingDataResponse}` |
| `sock account erase` | `EraseAccount` | on a terminal, type the handle to confirm; off one, `--confirm <handle>` | `erased`; removes the token from the config file |

## Agent service

Local only: these commands call no RPC. The service they install runs `sock listen --as-puppet --project <dir> --exec <runner>`, which resolves the project's puppet each time it starts; the unit holds no credential. The runner and the skill are sock-integrations' (`runner/sock-runner`, `runner/lib.sh`, `agents/skills/sock/SKILL.md`), embedded in the CLI at a recorded commit.

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock agent install` | none | `--project <dir>` (default the working directory). Settings from `SOCK_RUNNER_AGENT` (default `claude`), `SOCK_RUNNER_PERMISSION` (default `default`) and, when set, `SOCK_RUNNER_SESSION`, `SOCK_RUNNER_MODEL`, `SOCK_RUNNER_TIMEOUT` and `SOCK_RUNNER_ALLOW_BYPASS`, passed through the runner's own check first. Paths and settings limited to `A-Za-z0-9._/@+-` (and `:` in values); every `PATH` entry must be absolute (the unit runs in the project); a relative `XDG_*` directory is ignored | Idempotent. Writes the runner to `${XDG_DATA_HOME:-~/.local/share}/sock/runner/<cli version>/`; writes and loads the project's unit under the label `sock-runner-service` uses (macOS `~/Library/LaunchAgents/ai.aeryx.sock-runner.<id>.plist`, `launchctl bootout` then `bootstrap gui/<uid>`; Linux `${XDG_CONFIG_HOME:-~/.config}/systemd/user/sock-runner-<id>.service`, `daemon-reload`, `enable --now`, `restart`), `<id>` the first 16 hex of the SHA-256 of the project's physical path; on Linux `loginctl enable-linger <user>`, saying linger stays on after uninstall, or when it fails the command to run; writes `~/.agents/skills/sock/SKILL.md`, replacing a file there only while it holds the skill's marker line and never through a symlinked `skills`, `sock` or `SKILL.md`; otherwise it leaves the file, says so and installs the unit anyway. Prints the label, unit, runner and `listen.log` paths and the command that checks the unit |
| `sock agent uninstall` | none | `--project <dir>`, which need not exist: the label comes from the path with its longest existing prefix resolved, and from the path as given when that differs | Stops and removes the project's unit; leaves the runner files, the skill and linger. `removed <label>`, or `no runner service installed for <dir>` |
| `sock agent status` | none | `--project <dir>` | `<label> loaded` or `not loaded`, the unit and `listen.log` paths; `<label> not installed: run sock agent install` |

## Headless agents

For agents on machines nobody watches ([headless agents](headless-agents.md)). A box holds an enrollment key and one Face ID tap on the owner's phone gives it its own machine key.

| Command | RPC | Args and flags | Output |
|---|---|---|---|
| `sock token` | none, or as needed: `StartPairing` and `FinishPairing`; `CreatePuppet`, `MintPuppetToken` (through the project puppet cache) | `--project <dir>` (default the working directory; `CLAUDE_PROJECT_DIR` wins when set, as `--as-puppet`); `--name <name>` (or `SOCK_NAME`) | The project puppet's token alone on stdout. Resolution is `client.ResolvePuppet`, its sources and precedence unchanged, with one step added last: when it finds no machine key, the enrollment key from `SOCK_ENROLL`, else `~/.config/sock/enrollment_key`, pairs the box and the new key is saved as the config file's `machine_key`, with the URL from the same source as the enrollment key (`SOCK_URL` with `SOCK_ENROLL`, the config file's `url`, else the default hub, with the file), then resolution runs again. The project: the git repository of `--project` when there is one; else `--name`; else the directory itself, the puppet named `<dir basename> <user>@<host>` (cut to 64), `/` named `root`; the "no project directory" refusal goes. Pairing prints to stderr "waiting for approval on your phone (pairing `<host>`)" and polls until a result or `expires_at`. Nothing applies: "no machine key: set SOCK_ENROLL to your enrollment key (Sock app, Settings, Agents)", exit non-zero. `PAIRING_DENIED`: "pairing denied on your phone; delete `<stamp>` to ask again", exit non-zero, and the stamp (`${XDG_STATE_HOME:-~/.local/state}/sock-integrations/pair-denied-<first 16 hex of sha256(enrollment key)>`, 0600) makes every later pairing with that key refuse "pairing was denied on your phone; delete `<stamp>` to ask again" until it is deleted. A `RATE_LIMITED` or transient `StartPairing` is retried, honoring `Retry-After`, within the 10 minutes. Expiry: "pairing not approved within 10 minutes" |
| `sock notify [text...]` | as `sock token`, then `NotifyOwner` | text or stdin; `--project` | `sent <message id>` to stderr |
| `sock ask [text...]` | as `sock token`, then `NotifyOwner`, then `Subscribe` as the puppet unless a `sock listen` of the same puppet runs | text or stdin; `--project`; `--timeout <duration>` (default 24h), bounding the wait for the answer, not pairing or waiting for another ask | Blocks until the first message the owner posts into the direct after the ask; prints its text on stdout and acks it. Deliveries posted before the ask, or in other conversations, are left unacked for whoever else reads them. Timeout: exit 2, nothing on stdout. One open ask per project puppet: a second `sock ask` for the same puppet on the box waits on a lock until the first returns. Priority over `listen`: an open ask registers in the puppet's state directory; a `sock listen` for the same puppet hands the owner's next message in the direct to it instead of running `--exec`, and does not ack it. While such a listener runs (it holds a lock in the puppet's state directory) the ask opens no stream, so it leases none of the listener's other deliveries; if the listener goes, the ask subscribes itself |
| `sock enrollment-key create` | `MintEnrollmentKey` | `--label` (default `enrollment`) | Token on stdout once, device id on stderr; warns on stderr that the previous enrollment key, if any, is revoked |

`~/.config/sock/enrollment_key` holds the key alone and is read only; nothing writes it but the person, so it can live in dotfiles beside a config file the box writes. Mode 0600 is checked, as the config file's is. `sock machine-key create` stays for anyone who prefers it. The resolution lives in `sock-client`'s `ResolvePuppet`. The directory fallback reaches every caller; pairing happens in `sock token`, `notify`, `ask` and `client.Auto`. Listeners, `--as-puppet` and `sock-mcp` use the paired key and never pair; with an enrollment key at hand and no machine key they fail with "no machine key: run sock token once to pair this machine (needs SOCK_ENROLL)".

## Not mapped

- `GetRegistrationPolicy`: read by `sock login` before it prompts for an invite; no command of its own.
- `RegisterPush`: registers an APNs token; a CLI has none.
- `OpenHistoryTransfer`: the apps' phone-to-desktop history transfer; a CLI holds no history to send or import.
- `GetHistoryTransferKey`: the apps' phone-to-desktop history transfer; a CLI holds no history to send or import.
- `ClaimHistoryTransfer`: the apps' phone-to-desktop history transfer; a CLI holds no history to send or import.
- `UploadHistoryChunk`: the apps' phone-to-desktop history transfer; a CLI holds no history to send or import.
- `ReceiveHistory`: the apps' phone-to-desktop history transfer; a CLI holds no history to send or import.
- `CloseHistoryTransfer`: the apps' phone-to-desktop history transfer; a CLI holds no history to send or import.
- `MarkRead`: reports a human's read position; the CLI has no read state, unread is an app concept.
- `GetSidebar`: arranges a human's app sidebar; the CLI has no sidebar.
- `CreateSection`: arranges a human's app sidebar; the CLI has no sidebar.
- `RenameSection`: arranges a human's app sidebar; the CLI has no sidebar.
- `DeleteSection`: arranges a human's app sidebar; the CLI has no sidebar.
- `ReorderSidebar`: arranges a human's app sidebar; the CLI has no sidebar.
- `AssignSection`: arranges a human's app sidebar; the CLI has no sidebar.
- `UnassignSection`: arranges a human's app sidebar; the CLI has no sidebar.
- `MintEnrollmentKey`: reached by `sock enrollment-key create` (Headless agents).
- `StartPairing`, `FinishPairing`: enrollment key and pairing box; reached by `sock token` and the commands built on it, never by a human session.
- `ListPairings`: the apps' pairing sheet; a CLI has no push to answer.
- `StartConfirmSignIn`: the apps' passkey confirmation; a terminal has no passkey prompt, so a gated command says to sign in again.
- `ConfirmSignIn`: the other half of `StartConfirmSignIn`; same reason.
- `StartApprovePairing`: the apps' pairing sheet; approving takes the phone's passkey prompt.
- `ApprovePairing`: the apps' pairing sheet; approving takes the phone's passkey prompt.
- `DenyPairing`: the apps' pairing sheet, likewise.
- `OperatorService`: the operator is not a human; it has its own CLI and console.
- `SignInWithEmail`: the apps' email sign-in; `sock login` signs in through the hub's terminal sign-in instead ([terminal sign-in](terminal-sign-in.md)).
- `SignInWithApple`: the apps' native Sign in with Apple; the CLI reaches Apple through AuthKit.
- `RegisterWithApple`: the apps' native Apple registration, likewise.
- `AddEmailSignIn`: the apps' Settings, likewise.
- `ListSignInIdentities`: the apps' Settings, likewise ([sign-in identities](sign-in-identities.md)).
- `RemoveEmailSignIn`: the apps' Settings, likewise.
- `SignInOperatorWithApple`: anonymous, but the console's sign-in, not a human's; the operator CLI keeps `sockd operator token mint`.

## Coverage

Human RPCs in [api](api.md), each with a command above: `StartTerminalSignIn`, `FinishTerminalSignIn`, `RegisterWithEmail`, `SignOut`, `GetMe`, `AcceptTerms`, `StartCheckout`, `OpenBillingPortal`, `GetAccounts`, `LookupHandle`, `UpdateDisplayName`, `ChangeHandle`, `ListDevices`, `RevokeDevice`, `MintMachineKey`, `CreatePuppet`, `ListPuppets`, `MintPuppetToken`, `ErasePuppet`, `ExportIdentityData`, `EraseAccount`, `CreateDirect`, `CreateGroup`, `AddMember`, `RemoveMember`, `Leave`, `ListConversations`, `Send`, `Subscribe`, `FetchPending`, `Ack`, `SetActivity`, `ExportMessagingData`, `BlockAccount`, `UnblockAccount`, `ListBlockedAccounts`, `FileReport`. Headless agents: `MintEnrollmentKey`, `StartPairing`, `FinishPairing` and `NotifyOwner` through `sock token`, `sock notify`, `sock ask` and `sock enrollment-key create`. Excluded with a reason: `RegisterPush`, `MarkRead`, `SignInWithEmail`, `SignInWithApple`, `RegisterWithApple`, `AddEmailSignIn`, `SignInOperatorWithApple`, `OpenHistoryTransfer`, `GetHistoryTransferKey`, `ClaimHistoryTransfer`, `UploadHistoryChunk`, `ReceiveHistory`, `CloseHistoryTransfer`, `ListPairings`, `StartApprovePairing`, `ApprovePairing`, `DenyPairing`, `StartConfirmSignIn`, `ConfirmSignIn`.
