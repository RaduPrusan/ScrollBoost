# Security Policy

## Supported versions

The latest public release/source on the default branch is the supported version.

## Reporting a vulnerability

Please report security issues privately by contacting the repository owner rather than opening a public issue with exploit details.

Useful details to include:

- affected version or commit;
- Windows version and whether ScrollBoost was running elevated;
- reproduction steps;
- expected and observed behavior.

## Trust and safety notes

ScrollBoost intentionally uses Windows mouse hooks, Win32 message posting / `SendInput`, and optional elevated autostart via Task Scheduler so it can accelerate scrolling across desktop applications. It does not need network access for normal operation.

If you no longer want it to run automatically, disable autostart from the app settings or remove the `ScrollBoost` registry Run entry / scheduled task.
