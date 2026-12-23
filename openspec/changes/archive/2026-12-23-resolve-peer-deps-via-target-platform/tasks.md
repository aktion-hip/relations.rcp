# Tasks

Note on verification: `mvn clean verify` compiles but runs no tests (`tests/` is outside the
reactor and there is no CI). Each task names its actual check. "Headless Equinox" means the
framework assembled from the built product's `plugins/` directory, as used in the archived
`fix-peer-sync-transfer` and `align-target-jsp-stack` changes. "Reference receiver" means the
command-line client rebuilt for `fix-peer-sync-transfer` (scratchpad tooling, not in the
repository).

## 1. Target platform

- [x] 1.1 Determine how Tycho 5.0.4 feeds extra Maven repositories into a Maven target location (a repository element in the target file if supported, otherwise the root pom's `<repositories>` or settings); verify by resolving one non-Central artifact (jvm-libp2p from Cloudsmith) and record the chosen mechanism in design.md
  - Checked: a cold resolve finds the Cloudsmith artifact, and design.md names where the repository is declared.
- [x] 1.2 Add the peer stack to the Maven location in `target-platform/target-platform.target` with exact versions: jvm-libp2p 1.3.7-RELEASE, noise-java 22.1.0, java-multibase v1.1.1, kotlin-stdlib 1.6.21 (with common, jdk7, jdk8), the 11 Netty 4.2.10.Final jars, protobuf-java 3.25.5, bcprov-jdk18on 1.78.1, slf4j-api 2.0.9, guava 33.3.1-jre, failureaccess 1.0.2, jakarta.json-api 2.1.3 and parsson 1.1.6; leave `includeDependencyDepth="none"`; verify `git diff --ignore-cr-at-eol --stat target-platform/` shows only the intended additions and the file is well-formed XML
  - Checked: the target file parses. `bcpkix-jdk18on` is omitted (see design Decision 3 and 1.4). `java-multibase` is in its own Maven location with `<instructions>` mapping Maven version `v1.1.1` to OSGi `0.0.1.v111`, because PDE's target editor cannot parse `v1.1.1`; the generated bundle id/version is unchanged.
- [x] 1.3 Run a cold resolve (`mvn -U clean verify` with an empty `-Dmaven.repo.local`); verify BUILD SUCCESS and per-jar resolution: the native-OSGi jars keep their own manifests, the plain jars (jvm-libp2p, noise-java, java-multibase, kotlin) get generated manifests, the resolved jar checksums match the jars currently in the peer bundle's `libs/`, and the generated bundle ids and whether any generated manifest imports `org.jetbrains.annotations` are recorded in design.md; if it does, add `org.jetbrains:annotations:13.0` (wrapped) and re-run the cold resolve
  - Checked: cold build succeeds with the recorded dependency set and the checksum comparison is noted.
- [x] 1.4 Confirm the dropped jars are not required: no kept target bundle imports packages from kotlinx-coroutines, the annotation-only jars, or `bcpkix`/`bcutil`, and no two resolved target bundles declare the same `Bundle-SymbolicName`; verify that `netty-codec-protobuf`'s mandatory `com.google.protobuf.nano` import is provided by the peer bundle's export of the vendored `protobuf-javanano` jar; verify by inspecting the resolved bundle manifests
  - Checked: no duplicate `Bundle-SymbolicName` among the 25 target bundles (in particular only one `com.google.protobuf`), no unresolved target-platform import caused by a dropped jar, and only the peer bundle supplies `com.google.protobuf.nano` from `libs/`.

## 2. Peer bundle

- [x] 2.1 In `ExportSender`, replace `new org.eclipse.parsson.JsonProviderImpl()` with `JsonProvider.provider()` and remove the `org.eclipse.parsson` import; verify `grep -rn "org.eclipse.parsson" bundles/org.elbe.relations.peer.libp2p/src` returns nothing and `mvn clean verify` compiles the peer bundle
  - Checked: the source no longer names a Parsson package and compiles against jakarta.json-api.
- [x] 2.2 Rewrite the peer bundle's `META-INF/MANIFEST.MF` and `build.properties`: remove the old `libs/` entries, keeping the vendored jars (`protobuf-javanano-3.0.0-alpha-5.jar` and `jvm-libp2p-1.4.0-RELEASE.jar`) on `Bundle-ClassPath` and in `build.properties`; add `Export-Package: com.google.protobuf.nano;version="3.0.0"`, and add `Import-Package` entries for all packages the bundle's own code and nested `jvm-libp2p` classes reference from other bundles (`io.netty.*`, `jakarta.json*`, `kotlin.*` including `kotlin.jvm.internal`, `com.google.common.*`, `com.google.protobuf`, `org.bouncycastle.*`, `org.slf4j`, `com.southernstorm.noise.protocol`, `io.ipfs.multibase*`) with version ranges matching the resolved exports (no range where a generated manifest exports unversioned packages); verify `mvn clean verify` resolves and compiles the bundle
  - Checked: the built bundle manifest keeps only the two `libs/` entries in `Bundle-ClassPath`, exports `com.google.protobuf.nano`, and the build resolves every import.
- [x] 2.3 Reduce `libs/` to the vendored jars (`jvm-libp2p-1.4.0-RELEASE.jar` and `protobuf-javanano-3.0.0-alpha-5.jar`), remove the stale `libs/` entries from `.classpath`, and rewrite `VENDORED.md` to record both jars and why they stay; verify `ls libs/` shows only those jars, `grep -rn "libs/" bundles/org.elbe.relations.peer.libp2p/` names only them, `git status` shows the other 33 jar deletions, and `mvn clean verify` still succeeds
  - Checked: only the two vendored jars remain and the build succeeds.

## 3. Product contents

- [x] 3.1 List the resolved peer stack bundles (native and generated ids from 1.3) as plugins in `features/relations.add.feature/feature.xml`; build the product and verify `plugins/` and `configuration/org.eclipse.equinox.simpleconfigurator/bundles.info` contain every one of them and `org.elbe.relations.peer.libp2p`
  - Checked: every peer stack bundle id appears in `bundles.info`.
- [x] 3.2 Ensure SPI Fly is active in the built product: check in the headless Equinox that `org.apache.aries.spifly.dynamic.bundle` is ACTIVE; if not, set its autoStart/startLevel in `products/relations.rcp.product/relations.rcp.product`, rebuild, and re-check; also make `org.eclipse.parsson` autoStart so its provider is registered; verify `jakarta.json-api` is RESOLVED, `parsson` is ACTIVE and no `BundleException` about `org.eclipse.parsson` or the serviceloader extender is logged
  - Checked: SPI Fly is ACTIVE and the JSON bundles resolve cleanly.

## 4. Runtime verification

- [x] 4.1 In the headless Equinox built from the product's `plugins/`, verify `org.elbe.relations.peer.libp2p` and every peer stack bundle are RESOLVED or ACTIVE and the log shows no unresolved requirement
  - Checked: `ss`/`diag` output for the peer bundle and its dependency bundles is clean.
- [x] 4.2 In the same headless Equinox, verify `JsonProvider.provider()` returns an instance of `org.eclipse.parsson.JsonProviderImpl` (class name check from a scratch check bundle or the DS activation path), and that opening an Export to Peer session with the reference receiver gets a `hello` frame
  - Checked: the provider lookup resolves to Parsson and a session starts.
- [x] 4.3 Complete a full transfer against the reference receiver and verify the receiver reports completion and the received file passes its SHA-256 digest check; verify the sender's `TransferOutcome` is `COMPLETED`
  - Checked: end-to-end transfer succeeds from the headless build.
- [x] 4.4 (User, in the IDE/GUI) Launch Relations from the working product, run Export to Peer with the companion app or reference receiver, and verify the transfer completes and the log contains no `BundleException` or `ServiceConfigurationError`
  - Checked: the user observes a completed transfer in the running application.

## Workflow follow-up

- Archive this change when the checks above are done. The vendoring workaround from the archived `fix-peer-sync-transfer` (tasks 1.1-1.3) is superseded by this change.
