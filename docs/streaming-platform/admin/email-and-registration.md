# Email & Registration

`/admin/settings/email`.

## Registration modes

`settings.registration_mode`, one of three, and **fails closed** on an
unrecognized/missing value — a typo'd setting can't silently reopen
signup:

| Mode | Behavior |
|---|---|
| `disabled` | `/register` shows "registration is closed" |
| `open` | Anyone can register |
| `invite_only` | Registration requires a valid `?invite=<token>` link |

## Invites

Admins can always create one; ordinary members can too when
`allow_user_invites` is on (`/invites`, viewer-facing page). A link
optionally restricts to one email address, expires after 14 days, and is
consumed exactly once. Non-admins can only revoke their own invites — that
ownership check lives in `invites::revoke` itself, not just in which route
can reach it, so a future caller can't forget it.

## Email verification

Self-registration always leaves `activated_at` NULL and emails an
activation link (`/activate/{token}`). Login rejects an unactivated
account the same way it rejects a wrong password — not a distinct error,
so a pending registration can't be used as a username oracle. A
CLI/admin-created account (`create-user`) is trusted immediately; only the
self-service path requires the click.

## Email templates

`/admin/settings/email/templates`. Two built-in, DB-editable
(`activation`, `invite`) — same code-default/DB-override shape as themes.
Substitution is a simple `{{ var }}` string replace, **not** a full
template engine — deliberately, so an admin's edit can't introduce a
template error that breaks account creation. Available variables:
`{{ username }}`, `{{ url }}`, `{{ site_title }}` (and `{{ inviter }}` on
the invite email).

## Providers

Pick the **active provider** independently of how many are configured —
switching back to SMTP doesn't require re-entering anything. Built-in:
SMTP (`lettre`, rustls transport). A plugin can add another — see
[Plugins → Email Provider Plugins](/streaming-platform/plugins/email-providers)
for the complete mechanism, including the network-sandboxing model that
makes it safe to let a plugin reach an arbitrary third-party API.

New provider appears in the picker only after a restart if it came from a
plugin installed while the server was already running — see
[boot-only state](/streaming-platform/architecture/overview#live-swap-vs-boot-only-state).
