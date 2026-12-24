# Y2KBox diagnostic archive

This repository stores diagnostic logs, guest traces, and screenshots used during Y2KBox game and application compatibility investigations.

It is separate from the [Y2KBox source repository](https://github.com/AhayriSG/Y2KBox) so diagnostic captures do not keep growing the emulator checkout.

## Historical captures

The `old/` directory is a historical archive of captures collected before this repository was created. Its contents are intentionally kept as they were, including their existing filenames and directory layout. They have not been sorted or renamed.

## New investigations

Add new captures in a directory named after the game or application, with a subdirectory for the issue or investigation when useful. Keep the original filenames where they help identify a capture.

For example:

```text
Game-Name/
└── rendering-issue/
    ├── README.md
    ├── screenshots/
    └── logs/
```

Add a short README when the evidence needs context: Y2KBox build, guest configuration, game version, reproduction steps, and what each file shows.

Screenshots captured from OBS recordings belong here. The OBS video recordings themselves are not part of this archive.

Avoid committing every temporary capture. Keep evidence that is useful for reproducing, understanding, or verifying an issue, and check logs for credentials or unrelated personal data before publishing them.

For capture instructions and diagnostic details, see the [Y2KBox Diagnostics Guide](https://github.com/AhayriSG/Y2KBox/blob/main/docs/DIAGNOSTICS.md).
