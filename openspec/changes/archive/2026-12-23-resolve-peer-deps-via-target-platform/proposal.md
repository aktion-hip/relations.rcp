# Proposal

## Why

The peer transfer bundle `org.elbe.relations.peer.libp2p` carries its 35 third-party jars
inside the bundle (`libs/`, listed on `Bundle-ClassPath` and in `build.properties`). That
is not how an Eclipse RCP application assembles dependencies: the jars bypass the target
platform and the OSGi resolver, their packages are not declared as imports, and every
update means replacing a binary by hand. The peer stack should be resolved as OSGi bundles
from the target platform like any other dependency.

This is now practical: the archived changes `fix-peer-sync-transfer` and
`align-target-jsp-stack` put the JSON implementation and SPI Fly into the target platform,
which is what the OSGi-native JSON lookup needs.

## What Changes

- Resolve the peer bundle's third-party dependencies as OSGi bundles from the target
  platform instead of jar files inside the bundle (all but one jar; see below):
  jvm-libp2p, noise-java, java-multibase, kotlin-stdlib, Netty, protobuf-java, bcprov,
  Guava, slf4j, jakarta.json-api and parsson.
- Add the peer stack to the target platform's Maven location with exact versions, plus
  the repositories the libp2p stack is published to (Cloudsmith, Consensys, JitPack).
  Jars without an OSGi manifest get a Tycho-generated manifest; jars that already carry
  one are used as native bundles. `java-multibase` sits in its own Maven location with
  explicit BND instructions that map its `v1.1.1` Maven version to the valid OSGi version
  `0.0.1.v111` so the PDE target editor can load the target.
- Drop artifacts that are not needed at runtime in OSGi: `bcpkix-jdk18on` (requires the
  unvendored `bcutil-jdk18on`, and is only referenced by the unused TLS channel), the two
  `kotlinx-coroutines` jars (no class references), and annotation-only jars unless a
  generated manifest imports them.
- Keep `protobuf-javanano-3.0.0-alpha-5.jar` as the single vendored jar in `libs/`,
  because `netty-codec-protobuf` mandatorily imports `com.google.protobuf.nano` and the
  jar's own manifest cannot provide it (it collides with `protobuf-java`). The peer
  bundle exports `com.google.protobuf.nano`; remove the other 34 `libs/` jars, their
  `Bundle-ClassPath`/`build.properties` entries and rewrite `VENDORED.md`; declare the
  packages the bundle uses in `Import-Package`.
- Look the JSON provider up through `JsonProvider.provider()` (OSGi ServiceLoader
  Mediator, with SPI Fly) instead of constructing `org.eclipse.parsson.JsonProviderImpl`,
  because Parsson's OSGi manifest exports only `org.eclipse.parsson.api`.
- Include the target-platform bundles the peer bundle now imports in the built product
  (via `relations.add.feature` as needed).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. This is a packaging change: Export to Peer keeps the same observable behavior, so
no spec-level requirement changes and this change sets `skip_specs: true`.

## Impact

- `target-platform/target-platform.target`: new Maven location entries and repositories;
  requires a cold resolve check.
- `bundles/org.elbe.relations.peer.libp2p`: `META-INF/MANIFEST.MF`,
  `build.properties`, 34 jars deleted from `libs/` (leaving `protobuf-javanano`),
  `VENDORED.md` rewritten, and `ExportSender.java` (JSON provider lookup).
- `features/relations.add.feature/feature.xml` and the built product's `bundles.info`.
- Runtime: `Export to Peer` must continue to complete a transfer end to end; verified in
  a headless Equinox and in the launched product.
- Other bundles that still vendor jars (`org.elbe.relations.indexer.lucene`,
  `org.elbe.relations.cloud.*`, `org.elbe.relations.biblio.meta`) are out of scope.
