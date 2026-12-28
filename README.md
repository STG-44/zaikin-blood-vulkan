# ZAIKIN Blood Vulkan

An independent Vulkan binding and resource-management layer for the Blood language.

**Status: planning / pre-alpha.** Implementation and performance are not yet verified; this repository establishes the design and initial backlog. This is an independent community project, not an official Blood project.

## Planned scope

- Generate low-level bindings from a pinned Khronos Vulkan registry revision, subject to upstream licensing and attribution.
- Validate C ABI, struct layout, alignment, calling conventions, handles and result codes.
- Offer explicit lifetime-aware resource helpers and minimal examples; keep raw bindings distinct from wrappers.

## Roadmap

- [ ] Audit Blood FFI capabilities, loader availability, and registry redistribution terms.
- [ ] Load Vulkan dynamically; enumerate instance version and extensions; compare struct layouts with a C reference.
- [ ] Create instance, select physical device and logical device, add validation-layer smoke tests.
- [ ] Add command submission, memory allocation and a minimal rendering example.

## First milestone: Validate Blood C ABI and enumerate Vulkan instance extensions

- [ ] Pin Blood and Vulkan registry/header revisions; document licensing and generator provenance.
- [ ] Validate representative ABI sizes/alignments against a C reference on Linux x86-64.
- [ ] Load the platform Vulkan loader and enumerate instance version/extensions with explicit error handling.
- [ ] Demonstrate a repeatable smoke test, preferably using a software Vulkan implementation when available.

## Boundaries

No complete Vulkan coverage or production-safe wrapper claims yet; no CUDA-specific dependency.

## Ecosystem

No required sibling library for the first milestone.

Other projects: [ZAIKIN Blood Math](https://github.com/STG-44/zaikin-blood-math) · [ZAIKIN Blood Benchmarks](https://github.com/STG-44/zaikin-blood-benchmarks) · [ZAIKIN Blood ECS](https://github.com/STG-44/zaikin-blood-ecs) · [ZAIKIN Blood Assets](https://github.com/STG-44/zaikin-blood-assets) · [ZAIKIN Blood Physics](https://github.com/STG-44/zaikin-blood-physics) · [ZAIKIN Blood Engine](https://github.com/STG-44/zaikin-blood-engine).

## Development and contributing

- English documentation and issue discussions are preferred for international contributors.
- Linux x86-64 is the first target; other platforms are goals, not confirmed support.
- Pin and document the actual Blood toolchain before introducing code. Keep source, tests, examples and benchmark results reproducible.
- Every change should include tests or a clear validation plan. Report compiler bugs with minimal reproductions and version information; do not publish secrets or third-party code without permission.
- Prefer simple, measurable implementations and small reviewed commits. Track experimental API changes explicitly.

## License

MIT — see [LICENSE](LICENSE).
