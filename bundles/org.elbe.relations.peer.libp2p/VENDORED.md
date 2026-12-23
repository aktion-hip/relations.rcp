# Vendored libraries

This bundle keeps two jars under `libs/`:

| Jar | Maven coordinates | Source |
|---|---|---|
| jvm-libp2p-1.4.0-RELEASE.jar | io.libp2p:jvm-libp2p:1.4.0-RELEASE | Cloudsmith (`https://dl.cloudsmith.io/public/libp2p/jvm-libp2p/maven/`) |
| protobuf-javanano-3.0.0-alpha-5.jar | com.google.protobuf.nano:protobuf-javanano:3.0.0-alpha-5 | Maven Central |

## Why these two jars remain

### jvm-libp2p-1.4.0-RELEASE.jar

`jvm-libp2p` is on this bundle's `Bundle-ClassPath`. Because it is loaded by this
bundle's classloader, `META-INF/MANIFEST.MF` must declare `Import-Package` entries for
every package its classes reference from other bundles: Kotlin (`kotlin.*`), Netty,
protobuf, Guava, BouncyCastle, slf4j, noise-java and java-multibase. Adding a jar without
adding all of its external imports causes `ClassNotFoundException` at runtime (for example
`kotlin.jvm.internal.Intrinsics`).

Packages referenced only by the unused TLS and QUIC code paths
(`org.bouncycastle.cert*`, `org.bouncycastle.operator*`,
`org.bouncycastle.asn1.edec`, `io.netty.handler.codec.quic`) are not imported because
their bundles are not part of the product; the peer uses TCP + Noise + mplex.

### protobuf-javanano-3.0.0-alpha-5.jar

`netty-codec-protobuf` 4.2.10.Final (resolved from the target platform) declares a
mandatory `Import-Package: com.google.protobuf.nano`, and jvm-libp2p's
`Negotiator$GenericHandler` uses `ProtobufVarint32LengthFieldPrepender` from that bundle
on every stream. The only artifact providing `com.google.protobuf.nano` is this jar, but
its own manifest cannot be used as an OSGi bundle: it declares
`Bundle-SymbolicName: com.google.protobuf` (colliding with `protobuf-java`) and exports
`com.google.protobuf`, not `com.google.protobuf.nano`.

The jar therefore stays on this bundle's `Bundle-ClassPath` (its nested manifest is
ignored) and the bundle exports `com.google.protobuf.nano` so `netty-codec-protobuf` can
wire to it.

## Notes

- Do not add other jars here; declare dependencies in
  `target-platform/target-platform.target` instead.
- When updating `jvm-libp2p`, re-check the packages its classes reference (`jdeps` or
  similar) and update `Import-Package` accordingly.
- If `netty-codec-protobuf` or `jvm-libp2p` is updated to a version that no longer needs
  `com.google.protobuf.nano`, remove the protobuf-javanano jar, its
  `Bundle-ClassPath`/`build.properties` entry and the `Export-Package` header.
