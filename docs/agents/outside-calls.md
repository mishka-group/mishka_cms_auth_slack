# Keys and what goes outside

Read this before you touch a secret, or what Slack is asked.

This package calls nothing itself. It names `Assent.Strategy.Slack` ("Sign in with Slack", OpenID Connect); the core runs the sign-in through it. There is no webhook.
The keys are those of the Slack app a site's owner makes in [api.slack.com/apps](https://api.slack.com/apps), with the user scopes `openid`, `email` and `profile`. Its redirect address is the site's
`SignInProvider.callback_url/1`: the site's address followed by `/api/auth/user/provider/callback`.

Slack takes an `https://` redirect URL only, so a plain `http://localhost` address does not work.

## What must stay true

1. **The client secret goes one way**: into the form and into the row, sealed. It is never shown again, logged or put in a
   job, an event or an error.
2. **A key is handed only for its own name**: `secret/2` answers `:client_id` and `:client_secret`, and `:error` for anything
   else.
3. **An email the provider did not verify signs nobody in.** Only an email Slack says is verified signs in.
4. **No token of Slack is kept.** The core keeps the provider and its user id alone.

## Secrets and AI

Hard rules 11 and 29 in full.

- **No secrets** in files, issues, commits or chat. The client secret is a core `:secret` setting of the site, handed only to
  the client that uses it. What a failure may say of a person: [errors.md](../principles/errors.md).
- **AI only through Mishka Automation**: this package asks for no draft and never names a model. A feature that needed one
  would ask Automation, an optional dependency.
