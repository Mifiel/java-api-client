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
      - ["mvn", "-B", "-Prelease", "verify"]
publish:
  mode: local-2fa
  trigger: tag
  environment: release
secrets: []
bot:
  registry_credentials: none
---

# Releasing com.mifiel:mifiel-api-client

Pip, Mifiel's release-preparer bot, opens the release PR. This repo has no release-please workflow or config, and no workflow creates tags.

Maven Central has no OIDC trusted publishing. Publish mode is `local-2fa`: Genaro publishes from his machine. Nothing in GitHub holds a Central Portal token or a GPG key.

The `release` environment gates only `.github/workflows/verify-release.yml`. That workflow checks the tag and runs `mvn -B verify`. It does not publish.

## Steps

1. Squash-merge the release PR. It updates `pom.xml` (`project.version`), `src/main/java/com/mifiel/api/Version.java` (`Version.STRING`), `CHANGELOG.md`, and the README installation snippets.
2. On the merge commit, a human signs and pushes the tag:

```sh
git tag -s vX.Y.Z -m "com.mifiel:mifiel-api-client X.Y.Z" && git push origin vX.Y.Z
```

3. Approve the `release` environment deployment so the tag verify workflow can run.
4. On Genaro's machine, from that same commit, build and sign, then upload:

```sh
mvn -B -Prelease verify
mvn -B -Prelease deploy
```

`mvn -B -Prelease verify` builds the source and javadoc jars. GPG signing is `maven-gpg-plugin` bound to the verify phase in the `release` profile. `central-publishing-maven-plugin` is in that same profile and uploads on `mvn -B -Prelease deploy`. A plain `mvn deploy` does not load it. `autoPublish` is false, so the upload does not release the files.

5. Open the deployment in the [Central Portal](https://central.sonatype.com) and click Publish.
6. Confirm `com.mifiel:mifiel-api-client:X.Y.Z` on repo1.maven.org.

No GitHub Release.

Never delete or move a pushed tag.

## Secrets and 2FA

- No Central Portal token anywhere in GitHub: not in repository, organization, or environment secrets. On Genaro's machine the token goes in the user-level `~/.m2/settings.xml`, under server id `central` (the same id as `publishingServerId`). That `settings.xml` must never be committed. The token expires and has to be rotated.
- The GPG private key should live on hardware and is not stored in GitHub. Publish the public key to a keyserver Central accepts (`keyserver.ubuntu.com`, `keys.openpgp.org`, or `pgp.mit.edu`). Central verifies signatures from those servers: https://central.sonatype.org/publish/requirements/gpg/
- `secrets` in this document is empty.
