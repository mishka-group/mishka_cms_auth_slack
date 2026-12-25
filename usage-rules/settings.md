# Settings

Each is per site, on the Security tab, in the "Sign-in methods" table.

| Key | Type | Default | What it changes |
|---|---|---|---|
| `auth.providers.slack.enabled` | boolean (the core's) | `false` | offers Slack on the site |
| `auth.providers.slack.client_id` | string | empty | the client ID of the site's Slack app |
| `auth.providers.slack.client_secret` | secret | empty | its client secret, stored sealed and never shown again |

The Slack app is made in [api.slack.com/apps](https://api.slack.com/apps), with the user scopes `openid`, `email` and `profile`, with the redirect address `<site address>/api/auth/user/provider/callback`.
