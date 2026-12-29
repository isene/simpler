## Simpler: files that are no text

This adds to the one page; all of its rules stay.

- A file that is no text: `b = sys.files.readBytes(path)` is of type `Bytes`: `b.length`, `b.at(i)` (a number
  0 to 255), `b.intAt(i, n)` (the whole number in the `n` bytes, 1 to 8, from place `i`, lowest byte first),
  `b.floatAt(i)` (the Float in 8 bytes), `b.textAt(i, n)` (those `n` bytes as text, as they are),
  `b.findByte(n, from)` (the place of the next byte `n` at or after `from`, or -1), `b.slice(from, to)` (a part,
  as new `Bytes`). Bytes cannot be changed, looped over or printed. `sys.files.writeBytes(path, b)` writes
  `Bytes`, or a `List[Int]` such as `[80, 75, 3, 4]`; `sys.files.appendBytes(path, b)` adds them to the end.
  `s.bytes` is a text as such a list. To copy a file, pass the `Bytes` on: `writeBytes(to, readBytes(from))`.
- A part of a big file: `sys.files.readBytesAt(path, from, n)` gives up to `n` bytes from place `from` as
  `Bytes`, and reads nothing else of the file. Fewer bytes come back at the file's end; none means the end,
  or a file that cannot be read. Use it for a file too big for memory, or a disk: read it in steps.
  From place 0 it also reads a file that has no places, such as a pipe or `/dev/urandom`.
- Bytes in and out of the program itself: with the path `"/dev/stdin"`, `readBytesAt` gives the next bytes
  that come in, up to `n`, and `from` is not used. With the path `"/dev/stdout"`, `writeBytes` and
  `appendBytes` put the bytes out where `sys.screen.print` puts text, in order with it.
