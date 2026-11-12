# Dual JVM mode

The dual JVM mode (native-compiled code and a guest HotSpot JVM in one process)
existed only because of the native image, and is gone. The native image was
removed in 2026-11 (issue #664): the engine, the `enso` command and the IDE run
only on the JVM. The design and the reasoning are in
[the removal spec](https://github.com/jdunkerley/enso/blob/develop/docs/superpowers/specs/2026-11-09-remove-native-image-design.md)
on `develop`.

This page stays only so old links keep working. Its content is in the git
history of this wiki.
