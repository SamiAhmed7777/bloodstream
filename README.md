# BloodStream

Media catalog and bounded read windows in native Blood, part of Sami Ahmed's independent Blood application ecosystem.

## Implemented

Catalog approved media metadata, read contiguous byte windows, reject unknown IDs, bound request size and handle short final windows.

## Verify

Blood 0.0.27 (b574eb11) is the development toolchain.

```sh
blood check
blood lint
blood test --engine vm
```

The source includes 3 executable VM tests demonstrating the public API, including failure cases.

## Scope and next steps

In-memory byte library, not an HTTP server or codec; metadata is not verified against a container, and no playback, network streaming, directory scanner, transcoder or authorization exists yet. Only pass media supplied by an authorized source. Reuse existing http and media packages.

This is a pre-alpha application core, not a production service. The Blood compiler and dependencies are themselves pre-alpha. The project does not duplicate existing generic upstream packages.

See the [ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md).

MIT license.
