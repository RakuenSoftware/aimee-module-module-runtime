# Aimee module: module-runtime

This is the independent `module-runtime` source-ownership repository.

This component executes inside the trusted C core. It
does not receive a bus principal, a process shim, or a grant. The repository is
the independently versioned source owner consumed by the server/KB core build.

The descriptor-owned production sources, tests, contracts,
and documentation are preserved at their canonical paths so their migration
history remains auditable.
Any non-owned compatibility headers required by the standalone C build are
declared separately, copied at canonical paths, and bound into the source digest.
