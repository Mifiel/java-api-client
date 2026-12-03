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

Publish mode is `ci-central-portal`. `.github/workflows/publish.yml` runs only on a `vX.Y.Z` tag. `verify-build` checks the tag name, the pom version, `Version.STRING`, and that the commit is on `master`. The org tag ruleset restricts who can create, move, or delete `v*` tags. It does not verify tag signatures, and the publish workflow does not check them. Signing release tags with `git tag -s` is a process step. `publish` runs in the `release` environment, checks out that commit, and runs `mvn -B -Prelease deploy`. `central-publishing-maven-plugin` uploads the bundle and waits until the deployment is `VALIDATED`. `autoPublish` is false, so a person still clicks Publish in the [Central Portal](https://central.sonatype.com). That click is the second gate.

The four secrets below are `release` environment secrets. Repository secrets and organization secrets stay empty of these values.

## One-time setup

### Release environment

Create the `release` environment:

- Required reviewers: `genaromadrid` and at least one other person.
- Prevent self-review: on.
- Deployment branches and tags: selected tags, pattern `v*.*.*`.
- Admin bypass: off.

### Central Portal user token

On the Central Portal account page, generate a user token. Store the username in `CENTRAL_TOKEN_USER` and the password in `CENTRAL_TOKEN_PASS`. `setup-java` writes a Maven `settings.xml` server `central` whose username and password are `${env.CENTRAL_TOKEN_USER}` and `${env.CENTRAL_TOKEN_PASS}`. The token expires. Rotate both secrets when it does.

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
2. On the merge commit, sign and push an annotated tag. Signing with `git tag -s` is a process step.

```sh
git tag -s vX.Y.Z -m "com.mifiel:mifiel-api-client X.Y.Z" && git push origin vX.Y.Z
```

The tag matches `^v[0-9]+\.[0-9]+\.[0-9]+$`. That version equals the pom `<version>` and `Version.STRING`. The tagged commit is an ancestor of `master`.

3. Approve the `release` environment deployment. The publish job checks out that commit, imports the release key, and runs `mvn -B -Prelease deploy`.
4. When the Maven log shows the deployment is `VALIDATED`, open it in the Central Portal and click Publish.
5. Confirm `com.mifiel:mifiel-api-client:X.Y.Z` on repo1.maven.org.

`central-publishing-maven-plugin` builds the `com/mifiel/mifiel-api-client/<version>/` bundle, writes the checksums, uploads it, and polls until `VALIDATED`.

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

The publish job runs `mvn -B -Prelease deploy`. `setup-java` imports `GPG_SIGNING_KEY` into an isolated GnuPG home, exports `GNUPGHOME`, and its post step deletes that home. `maven-gpg-plugin` 3.2.8 reads `MAVEN_GPG_PASSPHRASE` (set from `GPG_PASSPHRASE`) and uses loopback pinentry. `central-publishing-maven-plugin` 0.12.0 has `publishingServerId` `central`, `autoPublish` false, and `waitUntil` `validated`. A check without the release key is `mvn -B -Prelease verify -Dgpg.skip=true`. The release profile also pins `maven-source-plugin` 3.4.0 and `maven-javadoc-plugin` 3.12.0. The main build pins `maven-compiler-plugin` 3.6.1, `maven-resources-plugin` 2.6, `maven-surefire-plugin` 2.12.4, `maven-jar-plugin` 2.4, and `maven-assembly-plugin` 3.8.0. `distributionManagement` still points at `https://ossrh-staging-api.central.sonatype.com/service/local/staging/deploy/maven2/`. The Central plugin publishes the bundle. The release does not deploy to that legacy URL.
