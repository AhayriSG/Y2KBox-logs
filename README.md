# Y2KBox diagnostic archive

This repository stores diagnostic logs, guest traces, and screenshots used during Y2KBox game and application compatibility investigations.

It is separate from the [Y2KBox source repository](https://github.com/AhayriSG/Y2KBox) so diagnostic captures do not keep growing the emulator checkout.

## Historical captures

The `old/` directory is for the existing contents of `Y2KBox/logs/captures`. The planned migration will copy those files as-is, with their original filenames and directory layout. They are intentionally not being sorted or renamed.

## New investigations

Store new captures under a top-level directory named after the game or application. Inside that directory, create a subdirectory named with the Y2KBox commit ID used for the capture. This keeps evidence from different builds separate and makes it easy to identify which build produced each capture.

For example:

```text
Game-Name/
├── README.md
├── <y2kbox-commit-id>/
│   ├── capture-file.log
│   └── screenshot.png
└── <another-y2kbox-commit-id>/
    └── capture-file.log
```

Use the full or short commit SHA consistently as each subdirectory name. Keep one README.md in the game/application directory for shared context, such as the guest configuration, game version, reproduction steps, and descriptions of the captures.

Screenshots captured from OBS recordings belong here. The OBS video recordings themselves are not part of this archive.

Avoid committing every temporary capture. Keep evidence that is useful for reproducing, understanding, or verifying an issue, and check logs for credentials or unrelated personal data before publishing them.

For capture instructions and diagnostic details, see the [Y2KBox Diagnostics Guide](https://github.com/AhayriSG/Y2KBox/blob/main/docs/DIAGNOSTICS.md).
