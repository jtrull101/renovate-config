# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) policy for my repositories. Public repositories cannot
extend a preset that lives in a private one, so the policy is kept here on its own.

A repository uses it with:

```json
{
  "extends": ["github>jtrull101/renovate-config:renovate-policy"]
}
```

The policy waits a week after a release, squash-merges minor and patch updates once checks pass, and holds
major updates until they are approved on the dependency dashboard.
