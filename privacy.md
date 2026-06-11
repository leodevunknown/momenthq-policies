# Privacy Policy — MomentHQ

_Last updated: 2026-06-10_

## Who we are

MomentHQ is a **first-party content automation tool** operated by the owner of the
YouTube channels CryptoMoment, AImoment, and WealthMoment. It is **not a
multi-tenant service** — the only YouTube accounts it touches are the three
brand accounts owned by the operator, and the only end user of the app is the
operator themselves.

There are no third-party users, no public sign-ups, no shared databases.

## What data we access

When you authorize MomentHQ via Google OAuth, it requests the following YouTube
Data API v3 scopes against **only the brand YouTube channels you have
explicitly authorized**:

- `youtube.upload` — to programmatically upload short-form video clips
  (YouTube Shorts) to the authorized brand channel(s).
- `youtube.force-ssl` — required by Google to interact with the YouTube Data
  API over HTTPS for any write operation.
- `youtube.readonly` — to read post-upload metadata (video status,
  view/like/comment counts) for performance analytics on clips MomentHQ
  itself has uploaded.

We do **not** request access to your account email, profile information, the
contents of any channel except those you explicitly authorize, your watch
history, or any other Google service.

## What we store

OAuth refresh tokens and short-lived access tokens are stored **locally on
the operator's Mac** in `~/MomentHQ/config/social_tokens.json`. This file
never leaves the operator's machine. It is not transmitted to any third-party
server, never written to a remote database, and never shared with anyone
outside the operator.

The clip media files uploaded to YouTube are themselves stored locally during
processing and deleted after a configurable retention window. We do not back
up or transmit those files to any external service.

## What we do with the data

The retrieved view/like/comment counts are used **solely to inform the
operator's editorial decisions** about which clips perform best. They are not
shared, sold, or transmitted anywhere.

## How long we keep the data

OAuth tokens are kept locally until the operator either (a) re-authorizes
(replacing the old tokens), (b) deletes `social_tokens.json`, or (c) revokes
access in their Google Account at https://myaccount.google.com/permissions.

Analytics data is kept locally for as long as the operator finds it useful
and can be cleared at any time by deleting the relevant rows in the local
SQLite database.

## How you revoke access

Visit https://myaccount.google.com/permissions, find the MomentHQ app, and
click "Remove Access." The next time MomentHQ attempts to refresh its token,
it will receive `invalid_grant` and stop posting. The operator can also
simply delete `~/MomentHQ/config/social_tokens.json`.

## How we secure the data

The operator's Mac is the only device that ever sees the tokens, protected by
the operator's FileVault disk encryption and login credentials. No tokens
ever transit any network we control beyond the standard Google OAuth and
YouTube Data API HTTPS endpoints.

## Children's privacy

MomentHQ has no users under 13, in fact no public users at all — it is a
single-operator first-party tool.

## Changes to this policy

If the policy changes, we will update the "Last updated" date at the top of
this file.

## Contact

For any questions about this policy: cryptomoment.hq@gmail.com
