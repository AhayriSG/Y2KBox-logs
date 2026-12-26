# Y2KBox diagnostic archive

This repository stores diagnostic logs, guest traces, and screenshots used during Y2KBox game and application compatibility investigations.

It is separate from the [Y2KBox source repository](https://github.com/AhayriSG/Y2KBox) so diagnostic captures do not keep growing the emulator checkout.

## Historical captures

The `old/` directory is for the existing contents of `Y2KBox/logs/captures`. The planned migration will copy those files as-is, with their original filenames and directory layout. They are intentionally not being sorted or renamed.

## New investigations

Store new captures under a top-level directory named after the game or application. When organizing evidence for a particular issue or investigation, use a descriptive subdirectory beneath that game/application directory. Keep the original filenames where they help identify a capture.

For example:

```text
Game-Name/
└── rendering-issue/
    ├── README.md
    ├── screenshots/
    └── logs/
```

Add a short README alongside the captures when context is useful. Record the exact Y2KBox commit (full or short SHA), guest configuration, game version, reproduction steps, and what each file shows. This makes it clear which Y2KBox build produced the evidence.

Screenshots captured from OBS recordings belong here. The OBS video recordings themselves are not part of this archive.

Avoid committing every temporary capture. Keep evidence that is useful for reproducing, understanding, or verifying an issue, and check logs for credentials or unrelated personal data before publishing them.

For capture instructions and diagnostic details, see the [Y2KBox Diagnostics Guide](https://github.com/AhayriSG/Y2KBox/blob/main/docs/DIAGNOSTICS.md).
