# Streaming File Transfer

The Language Server can transfer files to and from the project in chunks, so
that the IDE can both upload and download very large files.

A few key requirements:

- We want to support resumption of transfers.
- We want to have transfers be as low-overhead as possible.
- Multiple transfers may be occurring at once.
- We want to keep implementation simple to avoid errors (ideally no state).

## Control

In order to make this portion of the protocol simple to manage, it is defined in
a stateless fashion. The Language Server provides three binary-protocol
messages:
[`file/writeBytes`](Language-Server-Protocol-Language-Server#filewritebytes)
(`WriteBytesCommand`),
[`file/readBytes`](Language-Server-Protocol-Language-Server#filereadbytes)
(`ReadBytesCommand`) and
[`file/checksumBytes`](Language-Server-Protocol-Language-Server#filechecksumbytes)
(`ChecksumBytesCommand`), each with a corresponding reply. We make the
following assumptions:

- Each request must be completed with a response before sending another request
  for the same file.
- Basic file information can be provided by the existing `file/info` API, which
  allows the IDE to create progress spinners and other such niceties.
- All requests and responses are contained within the `InboundMessage` and
  `OutboundMessage` containers respectively.

Rather than encoding a stateful protocol, the IDE controls the upload and
download of files by sending successive requests. To upload a file, it sends
`file/writeBytes` for each chunk; to download one, it sends `file/readBytes`.

Resumption of transfers is also handled by the IDE, which may keep track of what
portions of a file have been written or read.

### Concurrency

The language server natively supports running these file operations in parallel
as it spawns a separate request-handler actor for each operation. It does,
however, not provide any _intrinsic_ guarantees to its operation. As _all_ file
operations are evaluated in parallel, coordinating them for consistency is up to
the IDE.

For example, if you want to write bytes to a file `f1` and then checksum the
resulting file, you need to wait for the `WriteBytesReply` to come back before
sending `file/checksum(f1)`. Otherwise, there is no guarantee that the write has
completed by the time the checksum is calculated.

## Uploads in the IDE

When a file is dropped onto the graph editor, the IDE
(`app/gui/src/project-view/components/GraphEditor/upload.ts`) streams it into
the project's `data` directory with one `file/writeBytes` per chunk. After each
chunk it publishes the upload's progress through Yjs awareness, and the graph
editor shows it where the file was dropped until the upload finishes. In the
desktop app, a dropped file that has a path on disk is not uploaded at all; the
new node reads it from where it is, unless Shift is held during the drop.

The standard library also has `Visualization.file_uploading`, which returns a
`File_Being_Uploaded` dataflow error meant to mark the nodes that wait for an
upload. The IDE does not use it.
