# The mysetup.ai connection

How an agent connects to mysetup.ai, what each tool does, and what it changes.

## Connect

- **Address:** `https://mysetup.ai/mcp`, a remote MCP server over Streamable HTTP.
- **Sign-in:** OAuth 2.1 with PKCE (S256). The server publishes protected-resource and authorization-server metadata, and accepts dynamic client registration and Client ID Metadata Documents. No client secret or API key is needed.
- **Account:** a free mysetup.ai account. People sign in with Apple, GitHub, Google or X, then approve a consent page that names the app and the permissions it asked for.
- **Revoking:** a person can remove an app's access at any time from [their account](https://mysetup.ai/account).

## Permissions

| Scope | Allows |
| --- | --- |
| `setup:read` | Find and read public setups, read your own draft, prepare a preview |
| `setup:write` | Save or discard your private draft |
| `setup:publish` | Publish a reviewed draft, or withdraw your public setup |
| `skills:read` | Read the skills in your library and in the groups you follow |

An app that asks for `setup:read` alone gets a read-only connection. Each tool checks the scopes the token holds, and answers `insufficient_scope` when one is missing.

## Tools

| Tool | Class | Scope | What it does |
| --- | --- | --- | --- |
| `list_setups` | Read | `setup:read` | Finds public setups |
| `get_setup` | Read | `setup:read` | Reads your draft, or a public setup |
| `update_draft` | Write | `setup:write` | Saves or discards your private draft |
| `preview_draft` | Write | `setup:read` | Creates a private review of the draft |
| `set_publication` | Sensitive write | `setup:publish` | Publishes a reviewed draft, or withdraws your public setup |

A setup is one person's public page about how they work with AI. A draft is private to its owner. Nothing becomes public except through `set_publication`.

### list_setups

Finds public setups. It never returns drafts or full documents.

- **Input:** `query` (text, up to 100 characters), `limit` (1 to 20, default 5), `cursor` (from a previous page).
- **Output:** `setups`, each with `handle`, `displayName`, `summary`, `revision`, `publishedAt` and `url`; `hasMore`; `nextCursor`.
- **Side effects:** none.

### get_setup

Reads one setup.

- **Input:** `target` (`self` or `public`), `handle` (required for `public`, not accepted for `self`), `includeGuide` (default true).
- **Output for `self`:** your draft and its version, your published revision, and a writing guide.
- **Output for `public`:** the published page for that handle, its `url`, and guidance for comparing it. The page is someone else's writing and is returned as reference material.
- **Side effects:** none.

### update_draft

Saves the whole draft, or discards it. The draft stays private.

- **Input:** `operation` (`update` or `discard`), `expectedVersion`, and for an update `baseRevision` and `changes`. `changes` may hold `markdown` (up to 64 KB), `displayName` (up to 80 characters), `summary` (up to 280), `changeNote` (up to 500) and `meaningfulChange`.
- **Output:** `draftVersion`, `baseRevision`, `validation.errors` and `nextStep`.
- **Side effects:** replaces or removes the owner's private draft. A save made against an older version is refused with `version_conflict`, so a newer edit is never overwritten.

### preview_draft

Creates a review of the exact draft, for the owner to read before publishing.

- **Input:** none.
- **Output:** `readyToPublish`. When true: `reviewId`, `draftVersion`, `expectedBaseRevision`, `previewUrl`, `expiresInSeconds` (900) and a summary of what changed. When false: `validation.errors`.
- **Side effects:** stores a review record that expires after 15 minutes. It publishes nothing and the link opens only for the owner.

### set_publication

Makes the reviewed draft public, or takes the public setup down. This is the only tool that changes what other people can see.

- **Input:** `operation` (`publish` or `withdraw`).
  - Publish: `publication` with `reviewId` (from `preview_draft`), `expectedBaseRevision`, `idempotencyKey` (16 to 128 characters) and `confirmPublication: true`.
  - Withdraw: `withdrawal` with `expectedRevision`, `expectedVersion`, `idempotencyKey` and `confirmWithdrawal: true`.
- **Output:** a receipt with `revision`, `url`, `reviewId`, `idempotencyKey` and `publishedAt`.
- **Side effects:** publishing makes the page, display name, handle, summary and history public at `https://mysetup.ai/u/<handle>`. Withdrawing removes the page from public view.
- **Repeats:** sending the same request with the same `idempotencyKey` returns the same receipt and changes nothing. Reusing a key for a different request is refused with `idempotency_conflict`.
- **Approval:** an agent should call it only after the person has read the preview and said to publish.

## Skills

The server also implements the MCP skills extension (`io.modelcontextprotocol/skills`). It adds no tools.

- Every connection can read two built-in skills, `update-my-setup` and `compare-setup`.
- A connection with `skills:read` can also list and read the skills in the person's library and in the groups they follow. These are read-only over this connection and private to the account unless the person has shared them.

## Errors

A failed call returns `isError: true` with a `code` and a plain `message`. These are the codes an agent is most likely to see.

| Code | Meaning |
| --- | --- |
| `insufficient_scope` | The connection was not given the permission this tool needs |
| `rate_limited` | Too many calls. Wait 60 seconds |
| `version_conflict` | The draft or page changed since it was read. Read it again |
| `no_draft` | There is no draft to preview or publish |
| `incomplete_draft` | The draft is missing something required, such as a display name |
| `source_too_large` | The Markdown is over 64 KB |
| `daily_limit` | The account has saved its draft too many times today |
| `idempotency_conflict` | The key was already used for a different request |
| `setup_not_found` | No published setup has that handle |
| `reauthentication_required` | The person needs to sign in again |
| `service_unavailable` | Something failed on our side. Read the setup again before retrying a write |

## Limits

- About 120 reads a minute for each account.
- About 30 writes or previews a minute for each account.
- 200 draft saves a day for each account.

## Data

The server receives only what a tool call sends: the search text, a handle, or the draft the person asked their agent to save. It does not read the conversation. Drafts and published pages are stored under the person's account until they change or delete them. See the [privacy notice](https://mysetup.ai/privacy).

Help: https://mysetup.ai/support
