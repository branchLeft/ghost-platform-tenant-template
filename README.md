> Retired on 2026-11-28: new tenants are not created from this template. A tenant is a record in the portal database, applied by the provisioning controller. This repository is kept until the platform's first tenant has moved, and is then archived.

# ghost-platform-tenant-template

GitHub template repo for a tenant's infrastructure stack on the branchLeft Ghost
hosting platform. A run of the platform's provisioning flow generates a repo
from this template, substitutes its placeholders and opens a handover pull
request — one repo per tenant, never a shared roster.

## What this repo is, and isn't

- **`branchLeft/ghost-platform`** (public) holds the reusable, tenant-anonymous
  `GhostTenant` Pulumi *component*, published as
  `@branchleft/ghost-platform-tenant` on GitHub Packages — what a tenant's
  configuration looks like, with no tenant's name, hostname or credentials
  anywhere in it.
- **A repo generated from this template** holds one tenant's actual stack
  invocation — its own slug, hostname, UID, port and credentials.

One Pulumi program (`index.ts`), one stack, one tenant.

**This stack creates nothing.** The component declares no cloud resources,
because every durable thing a tenant uses already exists and is shared: the app
host and `db1` come from the estate's own stack, and object storage is an
account-level service. What is genuinely per-tenant is *configuration* — a
Compose stack carrying a runtime-isolation posture, a secrets file, a UID, two
volumes and a set of Ghost environment variables — and that is what this
renders. The stack is the versioned, reviewed, passphrase-wrapped record of it,
and its checkpoint is what the delete guard is meant to protect.

So `pulumi up` here is not a deploy. Its useful products are outputs an
operator places on the host by hand, and a template the host fills:

| Output | Goes to |
|---|---|
| `composeFile` | `/opt/branchleft/<slug>/compose.yml`, root-owned |
| `secretsEnvTemplate`, `secretKeys` (key names only, plain) | filled on the host into `/etc/branchleft/<slug>.env`, root-owned `0600`; see **Secrets live on the host** |
| `provisionScript` | run as root on the app host, before the unit is enabled (was `hostProvisioningCommand` before 6.0.0) |
| `imageEnvFile`, `edgeSiteBlock`, `ghostSettings` | new in 6.0.0: the image env file, the tenant's edge site block (JSON) and its Ghost settings (JSON) |
| `edgeRequestBodyMaxSize` | this tenant's site block in the edge's site registry, in `branchLeft/shared-infra` |
| `image` | read by the deploy job and piped to `branchleft-deploy` over this repo's slot key |

The only thing this repo's CI puts on a host is that last one: an image
reference. `compose.yml` and the secrets file are never written by an automated
path, because between them they *are* the runtime-isolation posture — a stack
that silently loses one line of it still starts, still serves, and has dropped a
boundary.

## No GCP

Nothing in a generated tenant repo touches Google: no service account, no
Workload Identity Federation, no KMS-wrapped secrets provider, no GCS state
bucket. State is a Hetzner Object Storage bucket reached through
`PULUMI_BACKEND_URL`, and this stack's secrets are wrapped by a passphrase
minted for this tenant alone.

The provider-enforced repository pin that WIF gave is **not replaced like for
like**. Its replacement is that every credential this repo holds is an
environment-scoped secret on `production`, readable only by the one job that
declares that environment.

## Placeholders

`scripts/generate-tenant-repo.py --slug <slug>` substitutes these `__LIKE_THIS__`
tokens when a tenant's repo is generated from this template. The provisioning
flow runs that script from the fresh clone rather than carrying its own copy of
the substitution list — which files carry a placeholder is a property of this
repo, and a duplicate list in another repository's workflow goes stale the first
time a placeholder is added to a new file, silently.

The names, the files that carry them and the values they become are one table,
`scripts/placeholder_table.py`; the generator and the check both read it, so a
placeholder is added there, and the table below must match it
(`scripts/test_assert_placeholders_substituted.py` fails when it does not).

The script refuses if any placeholder survives anywhere in the tree, and
`scripts/test_generate_tenant_repo.py` runs the whole generation against a copy
of this repo's own tracked files on every push — so a placeholder added to an
unlisted file fails here rather than shipping into a tenant repo as a literal
token. It also refuses a slug the tenant name register already holds (read from
`scripts/tenant-names.json`, a copy of `registers/tenant-names.json` in
branchLeft/ghost-platform, which the unit tests compare with the published
register) and one too long for MySQL's account-name limit, before the script
changes anything.

CI additionally refuses to type-check or deploy while either token remains
unsubstituted (`scripts/assert-placeholders-substituted.py`).

| Placeholder | File | What it becomes |
|---|---|---|
| `__TENANT_PULUMI_PROJECT__` | `Pulumi.yaml` | The Pulumi project name. Every tenant stack shares one state bucket and the object path derives from this, so a duplicate is a collision. |
| `__TENANT_NAME__` | `.github/workflows/infra-ci.yml`, `README.tenant.md` | The Pulumi stack name, equal to the `slug` stack config value. |

One file is swapped rather than substituted in place: provisioning renames
`README.tenant.md` over this `README.md` and then substitutes its placeholders,
so a generated repo's landing page describes that tenant's stack instead of
calling itself a template.

`scripts/assert-no-tenant-deletes.py` no longer carries a placeholder because it
no longer exists here — the guard ships inside
`@branchleft/ghost-platform-tenant` at `scripts/assert-no-tenant-deletes.py`, so
it travels with the component whose plan it judges rather than being a copy that
drifts from it.

## Stack config

`Pulumi.<slug>.yaml`, split by who writes it.

**Written by the provisioning flow**, plain values, reviewable in the handover
pull request's diff:

| Key | What it is |
|---|---|
| `slug` | This tenant's slug. Compose project, systemd instance, `/opt/branchleft` directory, MySQL database and account, both volume names. |
| `siteUrl` | `https://<hostname>` this tenant serves. |
| `uid` | This tenant's reserved UID on its app host. **Allocated against the host**, never derived — see below. |
| `appHostPrivateIp` | The app host's **private** address. Every published port binds this alone. Not the address CI connects to. |
| `hostPort`, `hostPortB`, `healthPort` | This tenant's host-side ports, distinct per tenant on that host: blue/green slot A, slot B, and the sidecar port the edge probes. All three differ and are at least 1024. |
| `databasePort` | Optional, defaults to `3306`. |
| `zones` | The render core's `ZoneConfig` as an object: `demoZone`, `platformZone`, `ownedDomains`, `demoMailDomain`. Platform-wide, identical across tenants. 7.0.0 dropped `mailSpoolBaseUrl`; a stale one is ignored. |
| `hostnameVerifiedAt` | Only when `siteUrl` is outside `zones.platformZone` (a custom domain): the ISO instant it was verified. |
| `backupEncryptionRecipient` | This tenant's own single backup encryption recipient. |
| `image-pin.txt` (not config) | The image this tenant runs, digest-pinned: one line, the reference, in a file at the repository root that holds no ciphertext (read by `config.ts` as `imageRef`). Refused at preview if it carries no `@sha256:`. |
| `databaseHost` | `db1`'s private address. |
| `databaseMaxUserConnections` | Optional. The cap applied on `db1`, recorded so it is visible here. |
| `mediaEndpoint`, `mediaRegion` | Object Storage addressing, platform-wide. The endpoint host and the region must name the same location, or the failure is a 403 that reads as a credential problem. **There is no `mediaBucket` and no `mediaPublicBaseUrl`**: this tenant's bucket is `branchleft-media-<slug>`, derived from the slug inside the component. The bucket is the only boundary between this tenant's media and another tenant's, so it is deliberately not something a stack can set. |

**No secret is set here.** Since component 8.0.0 the stack holds no secret
value, so there is no `pulumi config set --secret` step and no `secure:` entry
in `Pulumi.<slug>.yaml`. See **Secrets live on the host**, below.

`uid` deserves its own note. It is host state: `provision_tenant_volume.py
--list-claims` on the app host reports which UIDs are already handed out, the
script refuses one another tenant holds, and it refuses changing a provisioned
tenant's UID because that is a data loss rather than an update. Nothing in a
config file can answer the allocation question for a host several tenant repos
deploy to.

## Mail config (required since 6.0.0)

The descriptor always carries a mail transport and a sending identity, so mail
is no longer optional. `mailFrom`, `bulkEmailBaseUrl`, `uploadCeilingMib` and
`rssBudgetMib` are gone: the sending address is derived by the render core, bulk
mail goes through the host's mail spool (by its service name on the tenant's
own mail network since tenant 7.0.0), and the
upload limits and caps are the render core's defaults.

| Key | Meaning |
|---|---|
| `mailHost` | SMTP submission host. |
| `mailPort` | Optional, defaults to `587`. |
| `mailUser` | SMTP user. |
| `bulkEmailDomain` | The tenant's own sending domain, outside every domain the platform owns. |
| `mailDkimSelector` | DKIM selector for that domain. |
| `mailCeiling`, `mailEstateCeiling` | Per-tenant and estate-wide send ceilings; the first must not exceed the second. |

## Secrets live on the host

**The stack holds no secret value.** From component 8.0.0 the program reads no
`requireSecret`, passes no `secrets` argument and exports no secret output, so
no credential reaches `Pulumi.<slug>.yaml`, the stack's checkpoint or a stack
output, and a credential that can read this repo's config or state cannot
recover one. What it exports instead is `secretsEnvTemplate`: the key names the
secrets file needs, with empty values, and `secretKeys`, the names alone.

The host fills the file. `app/provision/render_tenant_secrets.py` in
`branchLeft/ghost-platform` takes that template and a JSON object of KEY to value
on its stdin, and writes `/etc/branchleft/<slug>.env`, root-owned `0600`. The
values it takes are the tenant's database password (printed once by
`provision_tenant_db.py`), its Object Storage key pair, its SMTP and bulk-mail
credentials and the owner's address. The onboarding runbook in
`branchLeft/ghost-platform` (`RUNBOOK-tenant-onboarding.md`) has the exact
step. Nothing in this repo reads or holds them.

Two checks keep it so:

- `test/render.test.ts` (`pnpm test:render`) loads the program under Pulumi's
  mocks with a sentinel under each former secret key and searches every export,
  registered output and resource input. It fails on a Pulumi secret, an export
  off its reviewed list, or a sentinel anywhere, and carries leaking stand-ins as
  control cases so a silent all-clear is not possible.
- `scripts/assert-no-secure-stack-config.py` refuses a `secure:` entry, or a key
  named like a credential, in a committed `Pulumi.<stack>.yaml`. It runs as a
  pre-commit hook and as CI's `Committed-secret guard` job; its `--state` mode
  does the same for an exported checkpoint.

```bash
python3 scripts/assert-no-secure-stack-config.py --self-test
python3 scripts/assert-no-secure-stack-config.py --scan-tree .
```

## Repo variables and environment secrets

| Name | Kind | What it is | Written by |
|---|---|---|---|
| `PULUMI_BACKEND_URL` | variable | The full `s3://<bucket>/<this tenant's prefix>?endpoint=https://state.branchleft.co.uk&s3ForcePathStyle=true&region=…` state backend URL, not a bucket name. The endpoint must be the storage gateway. | provisioning |
| `APP_HOST_SSH_ADDRESS` | variable | The app host's **public** address. CI runs on GitHub-hosted runners and cannot reach the private one `appHostPrivateIp` names. | provisioning |
| `PULUMI_CONFIG_PASSPHRASE` | `production` env secret | This stack's own secrets passphrase, minted fresh at onboarding, never shared with another tenant or with the platform repo that created it. | provisioning |
| `PULUMI_ENCRYPTION_SALT` | `production` env secret | This stack's `encryptionsalt`, the `v1:`-prefixed value alone. | provisioning |
| `STATE_GATEWAY_ACCESS_KEY_ID` / `STATE_GATEWAY_SECRET_ACCESS_KEY` | `production` env secrets | This tenant's own credential for the state backend, minted by the storage gateway and confined by it to this tenant's own prefix. It reaches no other tenant's state. The login step refuses a backend whose endpoint is not `https://state.branchleft.co.uk`. | provisioning |
| `APP_HOST_DEPLOY_KEY` | `production` env secret | This tenant's own ed25519 slot key. **Written by an operator, never by provisioning** — minting a host credential and writing it to a repository in one unattended run is a credential-creating credential, which the deploy design exists to not have. | operator |

**A second environment, `production-plan`, for the plan job.** The `plan` job
previews the stack on main before the deploy job waits for its approval, so
whoever approves can read what the apply would do. A preview needs the same four
secrets as the apply (`PULUMI_CONFIG_PASSPHRASE`, `PULUMI_ENCRYPTION_SALT` and
the two `STATE_GATEWAY_*` keys), and no job outside the gated one may read them
from `production`. So the same four secret names are also set, with the same
values, on `production-plan`. That environment carries no reviewer (it would stop
the job before the plan exists) and **must** have a deployment branch policy
naming `main` alone; the plan job's first step refuses to run otherwise. It
holds no `APP_HOST_DEPLOY_KEY`, and the job runs no `pulumi up`. It cannot run
on a pull request, because a branch must not read these secrets: a pull request
is checked by the render under mocks, and the plan is made after the merge.

**A push that changes nothing skips the deploy job, and says so.** The plan job
publishes one value, `has_changes`, and the deploy job's `if:` skips it, and so
its approval, only when that is exactly `false`. It is `false` only when two
checks both find no change: the `plan-has-changes` action reads the Pulumi plan,
and `scripts/image-changed.py` compares `image-pin.txt` with the one the last
successful run on main shipped. The second exists because the deploy job also
puts the image on the host over SSH, which a plan of nothing but unchanged
resources does not show. Anything either cannot establish asks for the approval
as before. The first line of the plan job's summary says which way it went and
why; `scripts/image-changed.md` has the rules.

Set them in this order. Until the branch policy names `main` alone, any branch
could read the four secrets, so the secrets come last.

| Step | What                                        | Where                         | Set by                                                |
| ---- | ------------------------------------------- | ----------------------------- | ----------------------------------------------------- |
| 1    | create the `production-plan` environment, with no reviewer | repo settings  | an owner                                              |
| 2    | deployment branch policy: `main` alone      | `production-plan` environment | an owner, in repo settings                            |
| 3    | the four state and passphrase secrets above | `production-plan` env secrets | an operator, until provisioning is taught to write it |

**Environment secrets, never repository secrets.** A repository secret is
readable by any workflow run in the repo, including one added on a branch; an
environment secret is readable only by a job declaring that environment, which
here is the deploy job (and, for the four secrets above, the plan job on its
main-only environment). On a public tenant repo the environment also
carries a required-reviewer rule; on a private one it cannot, which is a plan
tier limit rather than a misconfiguration — the scoping is then the whole of
what the environment buys, and it is still the property that matters.

`known_hosts` is committed, not a secret: it holds the app host's SSH **host**
public key, and publishing it is what pinning means. It is filled from the
host-key register by the provisioning run, never by hand; a key is recorded once
from the host itself, never with `ssh-keyscan`. The deploy job refuses while it
carries no key line.

`pnpm install --frozen-lockfile` installs `@branchleft/ghost-platform-tenant`
using the workflow run's own `GITHUB_TOKEN`. The package is public on GitHub
Packages, but that registry rejects an unauthenticated request, so *any* valid
token works — a generated repo holds no long-lived package-read credential,
and none is copied into it.

## Running this locally

```bash
git clone https://github.com/branchLeft/<generated-repo>.git
cd <generated-repo>
nvm use   # or: corepack enable
pnpm install --frozen-lockfile
npx tsc --noEmit          # type-check only, no credentials needed
```

`pnpm install` needs a GitHub PAT with `read:packages` scope (see `.npmrc`).
Worktrees of this repo share pnpm's global content-addressable store
(`~/Library/pnpm/store` by default), so a second worktree's install hard-links
its dependencies from the first rather than downloading and copying them
again — see this repo's `CLAUDE.md`.
`pulumi preview`/`up` additionally need this stack's passphrase, its salt and the
Object Storage credentials for the state backend — see `RUNBOOK-bootstrap.md`.

## The encryption salt is not committed

`branchLeft/standards` PUL-12 bans a committed `encryptionsalt`. The salt is an
offline verifier for the stack passphrase — whoever holds it can test candidates
at their own rate, with no state backend and no cloud IAM in the loop. Encrypted
`secure:` config values stay committed regardless: a ciphertext with no salt
beside it is not an oracle.

The provisioning flow moves the salt to `PULUMI_ENCRYPTION_SALT` and deletes the
line before it commits the stack config, and the deploy job appends it back to
the working copy for that job alone. To apply by hand from a checkout, append
your own held copy and do not commit it:

```bash
printf '\nencryptionsalt: %s\n' "$PULUMI_ENCRYPTION_SALT" >> Pulumi.<slug>.yaml
```

`scripts/assert-no-committed-pulumi-secrets.py` is the mechanical check, because
Pulumi writes the salt back into the file itself during an ordinary
`pulumi config set` and the diff then looks like what the command was asked to
do. It runs as a pre-commit hook and as CI's `Committed-secret guard` job, and
its module docstring lists the shapes it cannot see.

```bash
python3 scripts/assert-no-committed-pulumi-secrets.py --self-test
python3 scripts/assert-no-committed-pulumi-secrets.py --scan-tree .
python3 -m unittest discover -s scripts -p 'test_*.py'
```

**The guard job needs to be a required status check to block anything.** Outside
a ruleset it reports red and the merge goes through anyway. It is deliberately
not a job the deploy depends on: a salt already on `main` is already in every
clone, so refusing to apply would take the site down without taking the salt
back.

## Delete-guard preflight

The guard is `node_modules/@branchleft/ghost-platform-tenant/scripts/assert-no-tenant-deletes.py`,
shipped inside the component. CI runs it against a real `pulumi preview --json`
plan. It has two halves.

**What it does refuse:** any `delete` or `replace` step in the plan. That
catches a slug change, which Pulumi renders as a delete and a create, and with
it the content volume rename that orphans this tenant's themes and settings on
the host under the old name.

**What it also refuses, from component `3.0.0` onward:** a change to any
identity field — `uid`, `stackName`, `contentVolume`, `adaptersVolume`,
`databaseName` or `appHostPrivateIp`. Each is a data migration rather than an
update, and each is now a real `update` step the guard compares rather than
something it silently fails to see.

> **This protection did not exist before `3.0.0`, and the history is worth
> keeping.** Under `2.0.0` and earlier, `GhostTenant` registered itself with
> empty inputs (`super(..., {}, opts)`), so a change to `uid` or
> `appHostPrivateIp` produced no step for `ghostPlatform:tenant:GhostTenant` in
> the plan at all, the guard's identity comparison matched zero steps, and it
> exited 0. That was reproduced rather than suspected: `uid` 30007 → 30099
> previewed clean, applied, and re-rendered `user: '30099:30099'` over a content
> volume owned `0700` by 30007. Fixed in
> [branchLeft/workspace#280](https://github.com/branchLeft/workspace/issues/280);
> a tenant repo pinned below `3.0.0` still has the gap.

**The preview above must keep `--show-sames` for this to work.** The `3.0.0`
guard refuses a plan carrying no step at all for the component, and Pulumi omits
an unchanged `ComponentResource` from `steps` without that flag — which is
indistinguishable from the component having stopped registering its identity.
Dropping the flag breaks every tenant change that touches no identity field.

```bash
GUARD=node_modules/@branchleft/ghost-platform-tenant/scripts/assert-no-tenant-deletes.py
python3 "$GUARD" --self-test
python3 "$GUARD" --verify-coverage node_modules/@branchleft/ghost-platform-tenant
```

`--verify-coverage` takes the package **root**: the script looks for
`dist/index.js` beneath what it is given, so pointing it at `dist` asks for
`dist/dist/index.js` and it reports a missing tree rather than a coverage
result.

## License

This repo's own source — the template scaffolding, its Pulumi program and its
scripts — is source-available under the [PolyForm Shield License
1.0.0](LICENSE). Neither `LICENSE` nor `package.json`'s `license` field is
named in `TEMPLATE_ONLY_PATHS` or `scripts/placeholder_table.py`, so `gh repo create
--template` — which is what provisions a tenant repo, not this repo's own
generator script — copies both, unchanged, into every repo generated from this
template. A generated tenant repo therefore inherits the Shield licence via both files, byte for byte.
