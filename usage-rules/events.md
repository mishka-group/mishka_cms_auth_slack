# Events

Mishka CMS Auth Slack fires no event, so there is no payload for a plugin to hear.

It hears `auth:providers`: it adds `MishkaCmsAuthSlack` to the `providers` list. A package that brings another provider is its own plugin
on that event, with the behaviour `MishkaCmsCore.Accounts.SignInProvider`; the core's moduledoc is its contract.
