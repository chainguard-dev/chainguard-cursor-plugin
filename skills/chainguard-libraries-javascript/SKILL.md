---
name: chainguard-libraries-javascript
description: Configure an npm/Node.js project to use Chainguard Libraries for hardened JavaScript packages. Use when the user wants to set up Chainguard Libraries for npm, Yarn, or pnpm, or asks about hardened Node.js packages.
---

# Chainguard Libraries for JavaScript

Chainguard Libraries provides hardened npm packages with reduced CVE exposure. Packages are distributed via a private npm-compatible registry that requires an auth token.

## Step 1: Configure npm (recommended)

The fastest path is `chainctl auth configure-npm`, which writes a project-level `.npmrc` for you using your current Chainguard session:

```bash
chainctl auth configure-npm
```

The session token expires within the hour, and the command prints when. Re-run it after that. It creates no long-lived credential, so it works for users who can only pull, and in CI after an OIDC login (see [CI/CD Configuration](#cicd-configuration)).

For environments that can't log in to Chainguard (build servers, CI without OIDC), request a long-lived pull token instead:

```bash
# Writes .npmrc with basic-auth credentials backed by a pull token
chainctl auth configure-npm --pull-token

# Optional: scope the pull token to a specific organization and lifetime
chainctl auth configure-npm --pull-token --parent=my-org --ttl=24h
```

`--pull-token` accepts the same options as `chainctl auth pull-token create`, and setting any of them implies `--pull-token`:
- `--ttl=24h` — token lifetime (default 30 days; max `8760h` / 1 year, `720h` on Starter, `168h` on Team).
- `--parent=my-org` — issue the pull token under a specific organization.
- `--name=my-ci-token` — label the pull token for easier identification later.

Each run with `--pull-token` creates a new pull token, which needs permission to create identities in the organization. A Starter organization holds at most 5 unexpired pull tokens, and each run uses one until it expires; `chainctl auth pull-token list` shows them.

## Step 1b (alternative): Mint a raw pull token

If you need the bare token (e.g., to inject into a `.npmrc` template or another tool), create one directly:

```bash
chainctl auth pull-token create --repository=javascript
```

A pull token is an identity ID and a token, and the registry accepts it only as Basic auth (`<identity-id>:<token>`), which npm reads from `_auth` as base64. Export it for use in templated config:

```bash
eval "$(chainctl auth pull-token create --repository=javascript --ttl=24h -o env)"
export CHAINGUARD_LIBRARIES_JS_AUTH=$(printf '%s:%s' "${CHAINGUARD_JAVASCRIPT_IDENTITY_ID}" "${CHAINGUARD_JAVASCRIPT_TOKEN}" | base64 | tr -d '\n')
```

## Step 2: Manual npm config (if not using `configure-npm`)

Set the Chainguard registry and auth token:

```bash
# Configure the registry endpoint
npm config set registry https://libraries.cgr.dev/javascript/

# Set the pull token as Basic auth
npm config set //libraries.cgr.dev/javascript/:_auth ${CHAINGUARD_LIBRARIES_JS_AUTH}
```

Or add a `.npmrc` file to your project root (do NOT commit the token — use an env var):

```ini
registry=https://libraries.cgr.dev/javascript/
//libraries.cgr.dev/javascript/:_auth=${CHAINGUARD_LIBRARIES_JS_AUTH}
```

## Step 3: Configure Yarn (v1 / Classic)

```bash
yarn config set registry https://libraries.cgr.dev/javascript/
```

Add to `.yarnrc`:

```
registry "https://libraries.cgr.dev/javascript/"
//libraries.cgr.dev/javascript/:_auth ${CHAINGUARD_LIBRARIES_JS_AUTH}
```

## Step 4: Configure Yarn (v2+ / Berry) or pnpm

Add to `.yarnrc.yml`:

```yaml
npmRegistryServer: "https://libraries.cgr.dev/javascript/"
npmAuthIdent: "${CHAINGUARD_LIBRARIES_JS_AUTH}"
```

Add to `.npmrc` for pnpm:

```ini
registry=https://libraries.cgr.dev/javascript/
//libraries.cgr.dev/javascript/:_auth=${CHAINGUARD_LIBRARIES_JS_AUTH}
```

## Step 5: Verify

```bash
npm install
# or
yarn install
# or
pnpm install
```

## CI/CD Configuration

In GitHub Actions, log in with an [assumable identity](https://edu.chainguard.dev/chainguard/administration/assumable-ids/) through OIDC, then write `.npmrc` from that session. Nothing outlives the job, and no pull token is created:

```yaml
permissions:
  id-token: write # federate with Chainguard through GitHub OIDC

steps:
  - uses: chainguard-dev/setup-chainctl@v0.5.1
    with:
      identity: <your-identity-id>

  - name: Configure npm for Chainguard Libraries
    run: chainctl auth configure-npm

  - run: npm ci
```

Or, for CI without OIDC, store the base64 of `<identity-id>:<token>` from a pull token (see Step 1b) as a secret, and reference it from the `.npmrc` `_auth` entry:

```yaml
env:
  CHAINGUARD_LIBRARIES_JS_AUTH: ${{ secrets.CHAINGUARD_LIBRARIES_JS_AUTH }}
```

## Notes

- Chainguard Libraries mirrors npm packages with patched dependencies. Package names and APIs are identical — no code changes required.
- Add `.npmrc` to `.gitignore` if it contains literal tokens (prefer env var interpolation instead).
- Packages not yet in Chainguard Libraries will not resolve from this registry — configure a fallback or check with Chainguard for coverage.
- Token refresh: re-run `chainctl auth configure-npm` (or `chainctl auth pull-token create --repository=javascript`) when the current token expires. The session token lasts under an hour; a pull token from `--pull-token` lasts 30 days by default, and `--ttl` changes it (up to `8760h`).
