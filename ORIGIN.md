# Codex edition provenance

This is the separately maintained Codex edition of https://github.com/tenfoldmarc/studio-plugin.
Claude feature version: **2.8.0**.
Source commit: `9cd4d8259f8f6460d5df5b4829a96e570351c256`. The two editions share the Reel effect renderer and picker assets.
The same source version and commit are bundled in `video-studio/upstream.json`.

Codex and Claude use the same product feature version. A matching number is a tracking convention:
it does not replace checking the source changes and testing the corresponding workflows.
Advance the shared feature version only after the relevant changes have been ported and checked.

Keep Codex-specific installation, updater and state adaptations in this repository. Keep shared
renderer/research fixes deliberate and reviewed. Do not configure pushes to the Claude repository.
