# Edigen Gradle Plugin
![Edigen Gradle Plugin Build](https://github.com/emustudio/edigen-gradle-plugin/workflows/Edigen%20Gradle%20Plugin%20Build/badge.svg)
![Maven Central Version](https://img.shields.io/maven-central/v/net.emustudio/edigen-gradle-plugin)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

This is a Gradle plugin which automatically generates an instruction decoder of an emuStudio CPU
plugin from a specification using [Edigen](https://github.com/emustudio/edigen).

It is a reimplementation of [edigen-maven-plugin](https://github.com/emustudio/edigen-maven-plugin) to be used with Gradle.

For more information, see [official documentation](https://www.emustudio.net/docdevel/emulator_tutorial/index/#CPU_HOWTO)
of emuStudio plugin development. 

## Usage

NOTE: The plugin is compiled against Java 11 (file version 55). Earlier Java versions are thus not supported.

Add Maven Central to the plugin repositories in `settings.gradle`:

```groovy
pluginManagement {
  repositories {
    mavenCentral()
    gradlePluginPortal()
  }
}
```

Apply the plugin in `build.gradle`:

```groovy
plugins {
  id 'net.emustudio.edigen-gradle-plugin' version '1.6.0'
}

edigen {
  decoderName = 'decoder.package.ClassName'
}
```

## Reference

The plugin provides a single task `generateSources` in the `edigen` group. It can be configured using the `edigen` extension block,
with the following parameters.

### Required parameters

- `decoderName` - the generated instruction decoder package + class name

### Optional parameters

- `specification` - the specification file location; _default_: `src/main/edigen/cpu.eds`
- `decoderTemplate` - the template to use for the decoder generation
- `decoderOutputDir` - the generated decoder output directory; _default_: `build/generated-sources/edigen/`. This path
   will be appended with the decoder package name
- `debug` - setting to true enables Edigen's debug mode

The extension uses Gradle properties (`RegularFileProperty`, `DirectoryProperty`, and `Property`), so values
can also be supplied through providers. The output directory is registered as a Java source directory
with a producer dependency on `generateSources`. Unchanged specifications, templates, class names, and
debug settings leave the task up-to-date. Task execution supports Gradle's configuration cache.

### Generated-source ownership

Use dedicated generated-source directories, separate from handwritten sources. A private preparation task stages
the generated file before `generateSources` can publish it. Invalid input fails that dependency before Gradle
can clean published outputs, including when local task history is missing.
Each output directory contains `.edigen-<owner>-owned-sources`, listing only sources written by this task.
The owner identifies the root-project directory and task path, so tasks or subprojects sharing an output directory
keep separate ownership records. On a class rename, the task removes obsolete files from that list;
unrelated files are preserved. A destination Java file
without an ownership entry causes failure instead of being overwritten.

When upgrading from a plugin version without ownership tracking, clean the old generated output once
(`clean` suffices for the default directories). Keep the ownership file alongside outputs in custom directories.

The decoder returns emuLib's `DecodedInstruction` with the address, length, text, and opcode bytes. Generated decoders
need emuLib 13. Separate disassembler configuration and generated disassembler classes are removed.

Specifications are read and decoders written in UTF-8. If a specification contains non-ASCII characters, set
`options.encoding = 'UTF-8'` for the `JavaCompile` tasks.

### Local generator verification

The built-in Groovy assertion runner exercises Gradle TestKit without an external test framework.
Both `test` and `check` run these functional checks. To verify against a sibling Edigen checkout:

```bash
./gradlew -PedigenPath=../edigen test
```

## Publishing to Maven Central

The plugin is published to [Maven Central](https://central.sonatype.com/) using the
[com.vanniktech.maven.publish](https://vanniktech.github.io/gradle-maven-publish-plugin/) plugin, configured in
`build.gradle`. Both the artifact coordinates (`net.emustudio:edigen-gradle-plugin`) and the signing setup are defined
there.

### Prerequisites

- A [Sonatype Central Portal](https://central.sonatype.com/) account with publishing rights for the `net.emustudio`
  namespace.
- A GPG signing key (all published artifacts are signed via `signAllPublications()`).

### Required credentials

The build reads the following credentials from Gradle properties (e.g. `~/.gradle/gradle.properties`) or environment
variables:

- `GPG_KEY` - the ASCII-armored GPG private key used for signing.
- `GPG_PASSWORD` - the passphrase for the GPG key.
- Maven Central (Central Portal) user token, provided to the `com.vanniktech.maven.publish` plugin as
  `mavenCentralUsername` / `mavenCentralPassword` (or the matching `ORG_GRADLE_PROJECT_*` environment variables).

Never commit these values to the repository.

### Releasing

1. Set the release version in `build.gradle` (remove the `-SNAPSHOT` suffix for a final release; keep it for snapshots).
2. Run:

   ```
   ./gradlew publish
   ```

   Snapshot versions are published to the Central Portal snapshots repository. Release versions are uploaded and, thanks
   to `publishToMavenCentral(true, DeploymentValidation.PUBLISHED)`, automatically released once validation succeeds.
3. Run `./gradlew publishToMavenLocal` to install the release in the local Maven repository.
4. After a release, bump the build version on `develop` to the next `-SNAPSHOT` version.

### Automated deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`. It runs `./gradlew publish` when the
`GPG_KEY`, `SONATYPE_USERNAME`, and `SONATYPE_PASSWORD` GitHub Actions secrets are available.
Set `GPG_PASSWORD` if the signing key requires a passphrase. If the workflow skips publishing, run the
release command locally with the Central Portal credentials.
