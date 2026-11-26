# ss-5b23f77e task assets

Build-time-only binary input for the LONG-HORIZON SWE task
`ss-5b23f77e-infinity-with-grpc-java-1dc17660` (Infinity Thrift-to-gRPC
migration). The task tree cannot vendor these bytes (Greenhouse house
`size` gate: 50 MiB), so the task's Dockerfiles download them at image
build time (where network is available) and verify the pinned sha256
before use. Nothing here is used at solve time or grade time.

## `vcpkg-delta.tar` (release `vcpkg-delta-v1`)

10 vcpkg binary-cache archives (grpc, protobuf, c-ares, utf8-range plus
the abseil/re2 version upgrades grpc pulls) as debug-stripped
derivatives of the proven image's cache: every `.a` passed through
`strip -g` (removes only `.debug_*` sections; `nm -g` + `ar t` verified
identical per file). Untouched entries are byte-identical to the proven
cache. Layout inside the tar: `<2-hex>/<sha>.zip` (+ `.part-NN` chunks
for the two files over 90 MiB) and `SHA256SUMS` over the rejoined zips.

Provenance: derived 2026-11-26 from the local proven image's vcpkg
cache for manifest+baseline+triplet of infiniflow/infinity
`1c3abda13cd6acda3eeea606241c72538c028506`; see the task's
`build/DECISIONS.md` (D26/D28/D29).
