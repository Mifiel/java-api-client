---
releasing_schema: 1
repo: Mifiel/java-api-client
default_branch: master
owners: ["@genaromadrid"]
packages:
  - id: api-client
    name: com.mifiel:mifiel-api-client
    path: "."
    registry: maven-central
    registry_url: https://repo1.maven.org/maven2
    visibility: public
    version_files:
      - path: pom.xml
        const: project.version
      - path: src/main/java/com/mifiel/api/Version.java
        const: STRING
    changelog:
      path: CHANGELOG.md
      format: keep-a-changelog
    tag:
      pattern: "v{version}"
      annotated: true
      signed: true
release_tool:
  name: manual
  mode: pr-only
  commands:
    prepare: []
    verify:
      - ["mvn", "-B", "-Prelease", "verify", "-Dgpg.skip=true"]
publish:
  mode: ci-central-portal
  workflow: .github/workflows/publish.yml
  trigger: tag
  environment: release
secrets:
  - name: CENTRAL_TOKEN_USER
    environment: release
  - name: CENTRAL_TOKEN_PASS
    environment: release
  - name: GPG_SIGNING_KEY
    environment: release
  - name: GPG_PASSPHRASE
    environment: release
bot:
  registry_credentials: none
---

# Releasing com.mifiel:mifiel-api-client

Pip, Mifiel's release-preparer bot, opens the release PR. This repo has no release-please workflow or config, and no workflow creates tags.

Publish mode is `ci-central-portal`. `.github/workflows/publish.yml` runs only on a `vX.Y.Z` tag. `verify-build` checks the tag and records the commit SHA. It does not build. `publish` runs in the `release` environment, checks out that commit, runs `mvn -B -Prelease verify`, and uploads one bundle to the [Central Portal Publisher API](https://central.sonatype.org/publish/publish-portal-api/) with `publishingType=USER_MANAGED`. The job waits until the deployment state is `VALIDATED`, prints the deployment id, and stops. A person then clicks Publish in the [Central Portal](https://central.sonatype.com). That click is the second gate.

The four secrets below are `release` environment secrets. Repository secrets and organization secrets stay empty of these values.

## One-time setup

### Release environment

Create the `release` environment:

- Required reviewers: `genaromadrid` and at least one other person.
- Prevent self-review: on.
- Deployment branches and tags: selected tags, pattern `v*.*.*`.
- Admin bypass: off.

### Central Portal user token

On the Central Portal account page, generate a user token. Store the username in `CENTRAL_TOKEN_USER` and the password in `CENTRAL_TOKEN_PASS`. The workflow builds `Authorization: Bearer` from the base64 of `username:password` inside the shell and sends that header on stdin. The token expires. Rotate both secrets when it does.

### Release signing key

Create a standalone release key. Replace `<EMAIL>` with the mailbox for this key before running the command. GnuPG asks for a passphrase. That passphrase is `GPG_PASSPHRASE`.

```sh
gpg --quick-gen-key "Mifiel Release Signing <EMAIL>" ed25519 sign 2y
```

Publish the public key. Central verifies artifact signatures against public keyservers (`keyserver.ubuntu.com`, `keys.openpgp.org`, and `pgp.mit.edu`): https://central.sonatype.org/publish/requirements/gpg/

```sh
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <fpr>
```

Export the armored secret key. Paste the whole block, including the BEGIN and END lines, into the `GPG_SIGNING_KEY` environment secret.

```sh
gpg --armor --export-secret-keys <fpr>
```

Generate a revocation certificate and keep `revoke.asc` offline. It stays off the repository and off GitHub.

```sh
gpg --output revoke.asc --generate-revocation <fpr>
```

`gpg --gen-revoke <fpr>` writes the same certificate.

After the export, delete the secret key from the local keyring. GnuPG asks for confirmation. The public key remains, so it can be sent to the keyserver again.

```sh
gpg --delete-secret-keys <fpr>
```

## Steps

1. Squash-merge the release PR. It updates `pom.xml` (`project.version`), `src/main/java/com/mifiel/api/Version.java` (`Version.STRING`), `CHANGELOG.md`, and the README installation snippets.
2. On the merge commit, sign and push an annotated tag. Sign it with a key GitHub already verifies for the tagger. The Maven files are signed later by the release key.

```sh
git tag -s vX.Y.Z -m "com.mifiel:mifiel-api-client X.Y.Z" && git push origin vX.Y.Z
```

The tag matches `^v[0-9]+\.[0-9]+\.[0-9]+$`. That version equals the pom `<version>` and `Version.STRING`. The tagged commit is an ancestor of `master`. GitHub must report the tag's `verification.verified` as true.

3. Approve the `release` environment deployment. The publish job checks out that commit, imports the release key, runs `mvn -B -Prelease verify`, and uploads the bundle.
4. Read the deployment id in the publish job log once the state is `VALIDATED`. Open that deployment in the Central Portal and click Publish.
5. Confirm `com.mifiel:mifiel-api-client:X.Y.Z` on repo1.maven.org.

The bundle layout is `com/mifiel/mifiel-api-client/<version>/`. Maven signs the jar, `-sources.jar`, `-javadoc.jar`, and pom. `mvn verify` does not write checksums, so the bundle step adds `.md5`, `.sha1`, `.sha256`, and `.sha512` for those four files. Checksums are not signed, and signatures are not checksummed. The jar-with-dependencies file is left out of the bundle.

No GitHub Release.

Never delete or move a pushed tag.

If the upload job fails, look up the deployment in the Portal before re-running it. A retry uploads a new bundle.

## Rotation and revocation

The release key is valid for two years. Before it expires, generate a new key with the same `gpg --quick-gen-key` command, publish the new public key to `hkps://keyserver.ubuntu.com`, and update `GPG_SIGNING_KEY` and `GPG_PASSPHRASE`. Ship one release signed by the new key. Then let the old key expire, or revoke it.

To revoke a key, import the offline revocation certificate, send the updated public key to the keyserver, and rotate `GPG_SIGNING_KEY` and `GPG_PASSPHRASE` to a new key:

```sh
gpg --import revoke.asc
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <fpr>
```

## Build profile

The publish job runs `mvn -B -Prelease verify`. `maven-gpg-plugin` reads `MAVEN_GPG_PASSPHRASE`, which the workflow sets from `GPG_PASSPHRASE`, and passes that passphrase to GnuPG on stdin with loopback pinentry. A check without the release key is `mvn -B -Prelease verify -Dgpg.skip=true`. The release profile pins `maven-source-plugin` 3.4.0, `maven-javadoc-plugin` 3.12.0, and `maven-gpg-plugin` 3.2.8. The main build pins `maven-compiler-plugin` 3.6.1, `maven-resources-plugin` 2.6, `maven-surefire-plugin` 2.12.4, `maven-jar-plugin` 2.4, and `maven-assembly-plugin` 3.8.0. `distributionManagement` still points at `https://ossrh-staging-api.central.sonatype.com/service/local/staging/deploy/maven2/`. The release does not deploy there.
