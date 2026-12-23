# Design

## Context

See proposal.md - Why. Current state that shapes the approach:

- `bundles/org.elbe.relations.peer.libp2p/META-INF/MANIFEST.MF` lists 35 jars under
  `Bundle-ClassPath`, mirrored in `build.properties`; `Import-Package` names only JDK,
  OSGi and `org.elbe.relations.services` packages. `VENDORED.md` records the coordinates.
- Of the 35 jars, 23 already carry OSGi manifests (Netty 4.2.10 x11, Guava 33.3.1,
  failureaccess 1.0.2, bcprov/bcpkix 1.78.1, protobuf-java 3.25.5, slf4j-api 2.0.9,
  jakarta.json-api 2.1.3, parsson 1.1.6, jsr305 3.0.2, checker-qual 3.43.0,
  error_prone_annotations 2.28.0, and the unused protobuf-javanano). The other 12 are
  plain jars: jvm-libp2p 1.3.7-RELEASE, noise-java 22.1.0, java-multibase v1.1.1,
  kotlin-stdlib 1.6.21 (+ common, jdk7, jdk8), kotlinx-coroutines-core 1.6.4 (+ -jvm),
  annotations 13.0, j2objc-annotations 3.0.0, listenablefuture 9999.0.
- The bundle's own code imports only `io.libp2p.*`, `io.netty.buffer`, `io.netty.channel`,
  `jakarta.json.*`, `kotlin.Pair` and `org.eclipse.parsson.JsonProviderImpl`.
- A reference scan of the class files shows jvm-libp2p references kotlin-stdlib,
  JetBrains annotations, protobuf, Netty, slf4j, BouncyCastle, Guava, noise-java and
  java-multibase; it does not reference kotlinx-coroutines or protobuf-javanano. Guava's
  own OSGi manifest imports only `com.google.common.util.concurrent.internal` (from
  failureaccess) and optional `javax.annotation`.
- `netty-codec-protobuf` 4.2.10.Final mandatorily imports `com.google.protobuf.nano` (its
  `ProtobufDecoderNano`/`ProtobufEncoderNano` classes use it) and jvm-libp2p's
  `Negotiator$GenericHandler` uses `ProtobufVarint32LengthFieldPrepender` from that bundle
  during stream negotiation. The vendored `protobuf-javanano` jar is the only source of
  `com.google.protobuf.nano`; its native manifest declares `Bundle-SymbolicName:
  com.google.protobuf` and exports `com.google.protobuf`, not `com.google.protobuf.nano`.
- `bcpkix` 1.78.1 mandatorily imports 27 `org.bouncycastle.asn1.*`/`oer.*` packages from
  `bcutil-jdk18on` 1.78.1 (`[1.78.1,1.79)`), which was not vendored; the platform ships
  `bcutil` 1.79.0, outside that range. jvm-libp2p references bcpkix only in the TLS
  security channel (`io.libp2p.security.tls.TLSSecureChannelKt`), which the peer does not
  use (Noise/TCP).
- Parsson's OSGi manifest exports only `org.eclipse.parsson.api`; `JsonProviderImpl`
  lives in the unexported `org.eclipse.parsson` package. `ExportSender` currently creates
  it directly (`new JsonProviderImpl()`), which only worked with the jar on
  `Bundle-ClassPath`.
- `org.apache.aries.spifly.dynamic.bundle` (SPI Fly) and the JSP stack are already in the
  target platform and `relations.add.feature` (from the archived
  `align-target-jsp-stack`). `jakarta.json-api` and parsson declare the ServiceLoader
  Mediator capabilities SPI Fly provides.
- The target platform already has one Tycho Maven location
  (`includeDependencyDepth="none"`, `includeDependencyScopes="compile"`,
  `missingManifest="generate"`) fed from Maven Central, and `relations.add.feature` is the
  established place for explicitly listed third-party bundles.

## Goals / Non-Goals

**Goals:**

- The peer bundle's dependencies are OSGi bundles resolved from the target platform,
  except one jar kept in `libs/` (`protobuf-javanano`) because `netty-codec-protobuf`
  mandatorily imports a package only that jar provides; the other 34 vendored jars,
  their `Bundle-ClassPath` entries and the bulk of `VENDORED.md` are gone.
- The dependency set is limited to what is needed at runtime; every kept jar keeps its
  current version.
- The JSON provider comes from OSGi wiring without relying on an unexported package.
- The built product contains and resolves all needed bundles and Export to Peer behaves
  as before.

**Non-Goals:**

- Migrating the other vendored bundles (`indexer.lucene`, `cloud.*`, `biblio.meta`).
- Changing the protocol, the JSON library choice, or any user-visible behavior.
- Taking the libraries from Orbit/p2 repositories unless a jar's own manifest cannot be
  used.

## Decisions

1. **Take the peer stack from the target platform's Maven location, pinning exact
   versions.** Append the runtime jars to a Maven location with
   `missingManifest="generate"`: jars with their own OSGi manifest are used as native
   bundles, plain jars get a Tycho-generated manifest. `includeDependencyDepth` stays
   `none` and every artifact is listed explicitly, so the tested combination of versions
   is what gets resolved.
   *Alternative:* `includeDependencyDepth="infinite"` from jvm-libp2p's POM. Rejected: it
   would pull unused POM dependencies (for example kotlinx-coroutines) and let versions
   drift from the tested set. *Alternative:* Orbit/p2 bundles for Netty, Guava,
   BouncyCastle, slf4j, protobuf and JSON. Rejected as the primary source because exact
   versions required by jvm-libp2p are not guaranteed in the pinned repositories, and
   jvm-libp2p, noise-java and java-multibase are not in any Eclipse repository anyway.
   **Extra repositories:** Tycho 5.0.4 parses `<repositories>` as a child of the
   `<location type="Maven">` element (`<repository><id>…</id><url>…</url></repository>`)
   and feeds those references into the resolver as additional remote repositories. The
   Cloudsmith and Consensys repositories are declared inside the main Maven location in
   `target-platform/target-platform.target`; verified by resolving
   `io.libp2p:jvm-libp2p:1.3.7-RELEASE` from `cloudsmith-libp2p`. **PDE-compatible
   version for `java-multibase`:** JitPack publishes the artifact under Maven version
   `v1.1.1`, which is not a valid OSGi/p2 version; Tycho maps it to `0.0.1.v111`, but
   PDE/m2e's target editor fails with "Neither raw version nor format was specified:
   v1.1.1". `java-multibase` therefore sits in its own Maven location (with the JitPack
   repository) carrying `<instructions>` that emit `Bundle-SymbolicName:
   wrapped.com.github.multiformats.java-multibase`, `Bundle-Version: 0.0.1.v111`,
   versioned `Export-Package` and optional imports — the same manifest Tycho generated by
   default, but loadable by PDE.

2. **Declare the dependencies with `Import-Package`, not `Require-Bundle`.** The peer
   bundle is currently an Import-Package bundle; importing packages keeps the contract
   at package level and matches the rest of the project. The generated manifests export
   all packages of a wrapped jar, so every package the peer bundle imports has a
   provider. *Alternative:* `Require-Bundle` (as `cloud.dropbox` does for the Dropbox
   SDK). Rejected because it couples to bundle identity and makes version ranges coarser.

3. **Drop jars that OSGi resolution does not need; keep one jar in `libs/` as an
   explicit exception.**

   | Dropped | Reason |
   |---|---|
   | `kotlinx-coroutines-core`, `-jvm` | no class references in jvm-libp2p, noise-java or java-multibase |
   | `bcpkix-jdk18on` | mandatory imports of `org.bouncycastle.asn1.{bsi,cmp,…}`/`oer.*` need `bcutil-jdk18on` 1.78.1, which was not vendored and cannot be satisfied by the platform's `bcutil` 1.79.0; only referenced by the unused TLS channel |
   | `checker-qual`, `error_prone_annotations`, `j2objc-annotations`, `jsr305`, `listenablefuture` | annotation-only for Guava/Kotlin; Guava's OSGi manifest imports none of them |
   | `annotations-13.0` | only if the generated manifests do not import `org.jetbrains.annotations`; otherwise wrap and keep it |

   **Exception: `protobuf-javanano` stays on the peer bundle's `Bundle-ClassPath`.**
   `netty-codec-protobuf` 4.2.10.Final mandatorily imports `com.google.protobuf.nano`, and
   jvm-libp2p's `Negotiator$GenericHandler` uses that bundle on every stream. The jar's own
   OSGi manifest is unusable (BSN `com.google.protobuf`, exports the wrong package), so it
   cannot be a native target bundle. Keeping the single jar in `libs/`, putting it on the
   peer bundle's `Bundle-ClassPath` and adding `Export-Package: com.google.protobuf.nano`
   to the peer manifest satisfies `netty-codec-protobuf`'s import; the nested jar's
   manifest is ignored, so there is no BSN collision. *Alternative:* wrap the jar as a
   separate target bundle with `ignoreExistingMetadata="true"` (works, but adds a bundle
   for a jar that has always lived in the bundle). *Alternative:* vendor
   `netty-codec-protobuf` plus the jar (two jars) and export
   `io.netty.handler.codec.protobuf` instead; more package exports and imports, no gain.
   *Alternative:* keep all 35 as wrapped/native bundles. Rejected: the BSN collision has
   to go, and the rest only adds bundles that supply nothing at runtime.

4. **Look the JSON provider up with `JsonProvider.provider()` through the OSGi
   ServiceLoader Mediator.** Parsson does not export the package holding
   `JsonProviderImpl`, so direct construction is impossible once parsson is a real bundle.
   `jakarta.json-api` and parsson already carry the `osgi.serviceloader` capability and
   the optional extender requirements; SPI Fly is in the target platform and the feature.
   `ExportSender` keeps a `static final JsonProvider` but initialises it with
   `JsonProvider.provider()`. The provider bundle must be ACTIVE before the peer component
   is used: `org.apache.aries.spifly.dynamic.bundle` and `org.eclipse.parsson` are set
   `autoStart="true" startLevel="3"` in `relations.rcp.product` (with `parsson` merely
   RESOLVED, `ServiceLoader` finds no provider and falls back to a failing class lookup). *Alternative:* wrap
   parsson by hand so `org.eclipse.parsson` becomes importable. Rejected: it re-creates
   the hand-built packaging and forks a deliberate upstream manifest. *Alternative:*
   replace jakarta.json with another OSGi-ready JSON library. Rejected: wider change for
   no benefit.

5. **Install the peer stack bundles explicitly through `relations.add.feature`.**
   Tycho's product closure can pull requirements transitively, but listing the
   third-party bundles in `relations.add.feature` (as SPIFly and Jasper are) makes the
   product contents auditable and keeps `bundles.info` deterministic. Bundle ids are read
   from the resolved target/platform after the cold resolve, including the ids Tycho
   generates for wrapped jars.

## Resolved target platform

Cold resolve with an empty local repository (`mvn -U clean verify`, 2026-12-23) succeeded.
All 25 resolved jar files have the same SHA-256 as the jars previously in the peer
bundle's `libs/`. The resolve was repeated after removing `bcpkix-jdk18on`; it completes
without p2 provisioning-plan warnings. No two of the 25 bundles share a
`Bundle-SymbolicName`, and no mandatory import refers to a dropped jar
(`netty-codec-protobuf`'s `com.google.protobuf.nano` import is provided by the peer
bundle's export of the vendored `protobuf-javanano` jar, see Decision 3).

Native bundles (own manifests kept): `io.netty.buffer`, `io.netty.codec-base`,
`io.netty.codec-compression`, `io.netty.codec-http`, `io.netty.codec-protobuf`,
`io.netty.common`, `io.netty.handler`, `io.netty.resolver`, `io.netty.transport`,
`io.netty.transport-classes-epoll`, `io.netty.transport-native-unix-common`,
`com.google.protobuf`, `bcprov`, `slf4j.api`, `com.google.guava`,
`com.google.guava.failureaccess`, `jakarta.json-api`, `org.eclipse.parsson`.

Generated (wrapped) bundles:

| Artifact | Bundle-SymbolicName | Bundle-Version |
|---|---|---|
| io.libp2p:jvm-libp2p:1.3.7-RELEASE | wrapped.io.libp2p.jvm-libp2p | 1.3.7.RELEASE |
| tech.pegasys:noise-java:22.1.0 | wrapped.tech.pegasys.noise-java | 22.1.0 |
| com.github.multiformats:java-multibase:v1.1.1 | wrapped.com.github.multiformats.java-multibase | 0.0.1.v111 |
| org.jetbrains.kotlin:kotlin-stdlib:1.6.21 | wrapped.org.jetbrains.kotlin.kotlin-stdlib | 1.6.21 |
| org.jetbrains.kotlin:kotlin-stdlib-common:1.6.21 | wrapped.org.jetbrains.kotlin.kotlin-stdlib-common | 1.6.21 |
| org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.6.21 | wrapped.org.jetbrains.kotlin.kotlin-stdlib-jdk7 | 1.6.21 |
| org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.6.21 | wrapped.org.jetbrains.kotlin.kotlin-stdlib-jdk8 | 1.6.21 |

Generated manifests export every package with a version (no unversioned export) and
declare all their `Import-Package` entries `resolution:=optional` plus
`DynamicImport-Package: *`. None of the generated manifests imports
`org.jetbrains.annotations` (class files reference the annotation types, but the
generated manifests do not import the package), so `org.jetbrains:annotations:13.0` is not
added.

### Implementation notes (verified 2026-12-23)

- Peer manifest carries `Export-Package: com.google.protobuf.nano;version="3.0.0"` and
  only `libs/protobuf-javanano-3.0.0-alpha-5.jar` on `Bundle-ClassPath`.
- In addition to the packages named by source imports, the peer manifest imports
  `io.libp2p.core.security`, `io.libp2p.core.transport`, `io.libp2p.transport` and
  `kotlin.jvm.functions`; they appear in bytecode descriptors (`secureSession()`,
  `TcpTransport::new`, `IdentityBuilder.setFactory`) and are required at compile/link
  time.
- Headless Equinox from the built product: all 25 target bundles plus the peer bundle
  are RESOLVED/ACTIVE, no framework error log; `JsonProvider.provider()` returns
  `org.eclipse.parsson.JsonProviderImpl`; the reference receiver gets `hello`, sends
  `request`, receives the manifest and file, verifies the SHA-256 and sends `result`;
  the sender's outcome is `COMPLETED`. The confirmation code matches on both sides.
- After splitting `java-multibase` into its instructed Maven location, a fresh cold
  resolve and product build succeed and the generated bundle manifest and feature entry
  (`wrapped.com.github.multiformats.java-multibase` 0.0.1.v111) are unchanged.
- **Final adjustment:** `jvm-libp2p` is no longer a wrapped target bundle; the peer
  bundle vendors `jvm-libp2p-1.4.0-RELEASE.jar` in `libs/` alongside `protobuf-javanano`
  and `relations.add.feature` no longer lists `wrapped.io.libp2p.jvm-libp2p`. The peer
  manifest's `Import-Package` was extended to every package the nested 1.4.0 classes
  reference from other bundles (Kotlin subpackages including `kotlin.jvm.internal`,
  Netty, protobuf, Guava, BouncyCastle, slf4j, noise-java, java-multibase), with
  TLS/QUIC-only packages intentionally omitted. Rebuilt product and headless transfer
  (TCP + Noise + mplex) verified: outcome `COMPLETED`, digest match, no framework error
  log.

## Risks / Trade-offs

- **Generated manifests may import more than expected** (for example
  `org.jetbrains.annotations`, or optional JDK packages) → inspect the generated manifests
  after the first resolve; add the missing wrapped bundle or drop the offending jar; do
  not silence a real missing package.
- **Non-Central repositories** (Cloudsmith for jvm-libp2p, Consensys for noise-java,
  JitPack for java-multibase) must be reachable during a cold resolve; JitPack builds on
  demand → verify a cold resolve with an empty local repository, compare the downloaded
  jars against the checksums of the jars being removed from `libs/`, and record the
  repository URLs in the target/pom/settings where Tycho reads them.
- **SPI Fly not active** when the JSON lookup runs → verify `JsonProvider.provider()`
  returns Parsson in the headless Equinox; if not, set SPI Fly's start level/autoStart in
  the product.
- **Resolution succeeds but runtime wiring fails** (missing import in the peer manifest,
  version range mismatch between bundles) → run the headless Equinox check and complete
  a transfer with the reference receiver, then the GUI check.
- **Target platform fragility**: the file mixes staging and release URLs; any edit
  requires a cold resolve with an empty local repository.

## Migration Plan

1. Add the peer stack to the target platform Maven location and the extra repositories;
   cold-resolve and confirm the bundle set and generated manifests.
2. Switch `ExportSender` to `JsonProvider.provider()`.
3. Remove all `libs/` jars except `protobuf-javanano-3.0.0-alpha-5.jar`; trim
   `Bundle-ClassPath` and `build.properties` to that jar; rewrite `VENDORED.md` to record
   the one remaining jar and why; add the needed `Import-Package` entries and
   `Export-Package: com.google.protobuf.nano`.
4. List the peer stack bundles in `relations.add.feature`; build the product and check
   `bundles.info`.
5. Verify in headless Equinox and in the launched product.

Rollback: revert the commit; the vendored jars are back in `libs/`.

## Open Questions

- Exact generated bundle symbolic names for the wrapped jars. Read from the resolved
  target platform before editing `relations.add.feature`.
