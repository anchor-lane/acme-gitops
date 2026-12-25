# acme-gitops

Sample GitOps repo for the example BYO team `acme` on [Forge](https://github.com/anchor-lane/anchorlane).
It holds no secrets and no real configuration.

Forge's `acme-apps` ApplicationSet (project `byo-acme`) turns every `<env>/<name>/config.yaml` in
this repo into the Argo CD Application `acme--<name>-<env>` in namespace `byo-acme-<env>`, using the
shared `forge-app` chart with `<env>/<name>/values.yaml`.

```
dev/<name>/config.yaml    # name (and chart settings), read by the ApplicationSet
dev/<name>/values.yaml    # forge-app values; secrets only by Secret name
prod/<name>/...           # written by promotion
```

See the Forge docs: `docs/byo/` (design, contract, security, onboarding guide).
