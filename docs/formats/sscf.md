# SSCF sound containers

[Documentation index](../README.md) | [Format evidence](../format-evidence.md)

An SSCF resource is a SEDB container whose subtype is `SSCF`. The reader in
`xivl_formats::sscf` resolves the SEDB prefix, the table header, three offset
tables, and every stream header, and it reports each stream's auxiliary chunks
and codec-specific head. It does not decode audio, resolve what the table
records mean, or write containers. SSCF is not a support-matrix format. This
page records observations, and the reader and census command make no support
claim.

## Evidence and identity

Observations come from a full census of the retail 1.23b install
(`game.ver` 2012.09.19.0001) that reads every `.DAT` file below `data/`. Run:

```powershell
cargo run --locked -p xivl-cli -- sscf-census "C:\path\to\FINAL FANTASY XIV"
```

The command takes an explicit client root, walks `data/` without following
symbolic links, reads only files that begin with `SEDBSSCF`, and prints one
canonical JSON report of counts, ranges, and distributions. The report carries
no file bytes. A failure lists at most five resource ids per error kind. A
file that cannot be read, or exceeds the input limit, is counted under the
`unreadable` failure kind and the walk continues.

Two retained pages agree with these observations.
`xivl-decomp:docs/resource/music-id-resources.md`, "Retained identities",
records `SEDBSSCF`, a u32 of 3 at `+0x08`, and the file size at `+0x10` for
resources `0x07FE000D` and `0x07FE0039`. Its "Bounded metadata check" records a
Vorbis comment packet with `LoopStart` and `LoopEnd` comments inside each
file. The SEDB prefix values are tabulated in
[SEDB, RES, and resource paths](sedb-res.md#sedb-container-header).

Three pages record how the client reads the container:

- `xivl-decomp:docs/resource/sscf-sound-records.md` covers the revision check,
  the tables, the sound entries, and the `MARK` chunk.
- `xivl-decomp:docs/resource/sound-stream-codecs.md` covers the codecs, the
  Vorbis head, and the loop units.
- `xivl-decomp:docs/resource/sound-playback-rules.md` covers the lookup of a
  sound number.

They are static readings of the executable. The reader uses none of the
client meanings taken from them.

Tier labels used below:

| Tier | Meaning |
|---|---|
| observed | Read from the files. The census counts back it, or the reader enforces it with zero failures over the install. |
| client | Read from the client executable, as the cited page records. |
| inferred | Follows from observations but nothing in the files states it. |
| unknown | A field or table whose meaning is not established. The reader carries the value and does not interpret it. |

All integers are little-endian.

## Layout

### SEDB prefix

| Offset | Field | Tier | Observed |
|---|---|---|---|
| 0x00 | `SEDB` | observed | all files |
| 0x04 | `SSCF` | observed | all files |
| 0x08 | u32 revision | observed value, inferred name | 2 in 736 files, 3 in 76958 files. The client refuses a value above 3 (client) |
| 0x0C | u16 flags | unknown meaning | `0x0400` in all files |
| 0x0E | u16 headerSize | observed | `0x30` in all files |
| 0x10 | u32 declared size | observed | equals the file size in all files |
| 0x14..0x30 | zero | observed | nonzero in 5 files, reported as the `prefix-field-nonzero` anomaly |

### Table header

The table header starts at `headerSize` (0x30) and is 0x30 bytes long. Table
offsets are absolute file offsets. Three u16 counts govern three arrays of u32
file offsets.

| Offset | Field | Tier |
|---|---|---|
| 0x30 | u16 count of sounds, for table C and the block E offsets | observed value (1 in all files), client pairing |
| 0x32 | u16 count of table A | client pairing |
| 0x34 | u16 count of the stream table | observed pairing |
| 0x36 | u16 bank number | client meaning, 920 distinct values from 0 to 9999 |
| 0x38 | u32 table A offset | client pairing |
| 0x3C | u32 stream table offset | observed pairing |
| 0x40 | u32 table C offset | client pairing |
| 0x44 | u32 reserved | observed zero |
| 0x48 | u32 block D offset | client target, zero in 733 files |
| 0x4C | u32 reserved | observed zero |
| 0x50 | u32 block E offset | client target, nonzero in all files |
| 0x54..0x60 | reserved | observed zero |

The stream table pairing is observed because every entry resolves to a stream
header whose extents end inside the file in all 84010 streams. The pairing of
the A and C counts with their offsets comes from the client accessors in
`xivl-decomp:docs/resource/sscf-sound-records.md`, "Header counts and tables".
The reader uses the same assignment and its tests pin that order. The file
layout agrees in a separate read of all 77694 headers, which the census command
does not report. Table A starts at 0x60 in every file. The distance from the
table A offset to the stream table offset is always four times the table A
count, rounded up to a multiple of 16. The same rule holds from the stream
table to table C with the stream count.

Table A holds 0 to 10 entries. Its count equals the stream count in most files
and differs in some. The reader keeps the offsets of the table A records, the
table C records, block D, and block E, and checks only that each lies inside
the input. The same page gives their client meaning:

| Target | Client meaning |
|---|---|
| Table A record | A track, which is a list of commands with u16 opcodes |
| Table C record | One layout record per sound. That it is a layout sound record of type 3 is inferred |
| Block D | An array of u32 offsets to rule records, read only for revision 3 and indexed by the sound entry |
| Block E | Sound entry 0. 0x50 begins an inline array of u32 sound entry offsets, governed by the count at 0x30 |

A sound entry refers to streams through its reference list. Each element holds
a track index and a stream index. Some sound kinds add a u32 to each element.
The page's "Sound entry" and "Kind and runtime class" sections own that layout.

The client forms a sound number as the bank number times 1000 plus the local
id of a sound entry (`xivl-decomp:docs/resource/sound-playback-rules.md`,
"Sound number to bank and entry"). Many files share one bank number, so it
does not identify a file.

### Stream header

Each stream-table entry is the absolute offset of a 0x20-byte stream header.

| Offset | Field | Tier |
|---|---|---|
| 0x00 | u32 codec data length | observed |
| 0x04 | u32 channels | observed |
| 0x08 | u32 sample rate | observed |
| 0x0C | u32 codec id | observed |
| 0x10 | u32 loop start | observed value, client unit by codec |
| 0x14 | u32 loop end | observed value, client unit by codec |
| 0x18 | u32 extra data length | observed |
| 0x1C | u16 auxiliary chunk count | observed |
| 0x1E | u16 unknown | observed zero in all streams |

Extra data follows the header and the codec data follows the extra data, so a
stream occupies `header + 0x20 + extraLength + dataLength`. The reader refuses
a stream whose end lies past the input. All 84010 streams pass.

Auxiliary chunks sit at the start of the extra data. A chunk is a four-byte
tag, a u32 length that includes those eight bytes, and a payload the reader does
not interpret. Only the tag `MARK` occurs, 286 times. The reader refuses a
chunk that is shorter than its own header or leaves the extra data. Bytes
after the chunks are the codec head.

The client does not treat 0x1C as a count. It tests bit 0 and skips at most one
chunk, without comparing the tag. In a `MARK` chunk it reads a loop restore
position at 0x08, a mark count at 0x10, and u32 mark positions from 0x14. The
positions are in sample frames. No reader was found for the u32 at 0x0C. The
client stores the chunk only on codec 6 paths. Of the 286 chunks, 284 belong to
codec 12 streams, for which no reader was found. That the marks are switch
points between channel groups is inferred. The source is
`xivl-decomp:docs/resource/sscf-sound-records.md`, "MARK chunk".

### Codecs

| Codec id | Streams | Tier of the name | Evidence |
|---|---|---|---|
| 12 | 83251 | `wave-format` observed, ADPCM client | The codec head begins with a WAVEFORMATEX-shaped record. Its format tag is 2 in 83241 streams and its channel count and sample rate match the stream header in the same 83241. The other 10 streams have zero channels and fewer than eight bytes of extra data. The client passes the record and the raw blocks to XAudio2. |
| 6 | 755 | Vorbis observed | A plain Vorbis identification header marker (`0x01` followed by `vorbis`) sits 16 bytes into the extra data in 599 streams. The client decodes codec 6 as Ogg Vorbis. |
| 1 | 4 | 16-bit PCM client | Extra data length is 0 in all four streams. The client builds the format from the stream header. |

The client meanings come from
`xivl-decomp:docs/resource/sound-stream-codecs.md`, "Codec dispatch" and
"ADPCM".

For codec 6, the first u16 of the extra data is 0 in 599 streams and `0x2002`
in 156. All 599 streams with 0 carry the marker at 16 and none of the 156 does.
The marker is absent from 147 of the `0x2002` streams. The other nine contain
the byte pattern at an offset other than 16 (152 in four streams, and 156, 668,
2520, 2656, and 8908 in one each).

The client reads the two bytes separately, as head type 2 and head size `0x20`
(`xivl-decomp:docs/resource/sound-stream-codecs.md`, "Codec 6 head"). A seek
table follows the head, and a Vorbis header block follows the seek table. For
type 2 the client XORs only that block with the single key byte at head offset
0x02, unless the block already starts with `OggS`. The codec data is not
changed. In the nine streams above the block is plain and the key is 0, so the
marker lies 28 bytes into the block, after its first Ogg page header. The
reader reports the first u16 and the marker offset. It does not apply the
transform or read the seek table.

Loop fields compared with the codec data length:

| Codec id | Both zero | End equals length | End below length | End above length | Start above end |
|---|---|---|---|---|---|
| 12 | 82707 | 0 | 279 | 265 | 0 |
| 6 | 195 | 558 | 0 | 1 | 1 |
| 1 | 1 | 0 | 3 | 0 | 0 |

The unit in the client depends on the codec
(`xivl-decomp:docs/resource/sound-stream-codecs.md`, "Loop points"):

| Codec id | Client unit |
|---|---|
| 1 | Sample frames, inclusive end |
| 6 | Byte offsets in the codec data |
| 12 | Sample frames, exclusive end. The client rounds both ends down to a multiple of the samples per block |

The file values agree. For codec 6 the loop end equals the codec data length in
558 streams. For codec 12 the end exceeds the length in 265 streams, so it is
not a byte offset into the codec data. The Vorbis comment loop values recorded
by the retained page are not the header values, so the header fields are not
those comments. The client loops from the header fields. That the comments have
no effect in the client is inferred.

## Retail census

The census scanned 140179 `.DAT` files (the count is `.DAT` files only and
specific to this install, so it differs from the file count of
[SEDB, RES, and resource paths](sedb-res.md)) and found 77694 that begin with
`SEDBSSCF`, all of which the reader accepts with no failure.

| Quantity | Observed |
|---|---|
| File size | 368 to 13456222 bytes, median 400, total 3116236639 |
| Files with zero streams | 43028, all in the 256 to 511 byte size bucket |
| Streams | 84010 |
| Stream count per file | 0 to 20, with 1 (11719 files), 2, 3 (19490 files), and 10 (674 files) the common cases |
| Table C count | 1 in all files |
| Codec ids | 12 (83251 streams), 6 (755), 1 (4) |
| Channels, codec 12 | 1 (81409), 2 (1832), 0 (10) |
| Channels, codec 6 | 1 (8), 2 (220), 4 (435), 6 (86), 8 (6) |
| Channels, codec 1 | 1 (3), 2 (1) |
| Sample rate, all streams | 746 distinct values from 0 to 49085. 44100 is the most common (3364 streams) |
| Sample rate, codec 6 | 44100 (747 streams) and 48000 (8) |
| Sample rate, codec 1 | 44100 (3 streams) and 48000 (1) |
| Anomalies | `prefix-field-nonzero` in 5 files, `loop-start-after-end` in 1 stream |

Codec 12 streams carry rates such as 44115 and 44081 that differ from a
standard rate. Their channel count and rate match the codec head, so the
header is self-consistent. Whether these values are authored pitch offsets is
unknown.

The report also carries the Vorbis head pairs (`vorbisHead`), the codec 12 head
tags, the auxiliary chunk tags, and the per-codec extra and codec data length
ranges. Run the command for those distributions.

## Reader behavior

`sscf::parse` takes the whole file. It returns a typed error and an offset for:

| Error kind | Condition |
|---|---|
| `bad-magic` | Not `SEDB`, or a subtype other than `SSCF` |
| `unexpected-end-of-input` | A fixed field runs past the input |
| `header-too-small` | `headerSize` is below 0x14 |
| `header-size-out-of-range` | The table header does not fit after `headerSize` |
| `declared-size-out-of-range` | The declared size exceeds the input |
| `table-out-of-range` | The stream table, or an entry it holds, lies past the input |
| `stream-out-of-range` | A stream header, or its extra data and codec data, ends past the input |
| `invalid-aux-chunk` | A chunk is shorter than eight bytes or leaves the extra data |

It records these as anomalies and continues: `header-size-unexpected`,
`declared-size-mismatch`, `prefix-field-nonzero`,
`reserved-header-word-nonzero`, `block-offset-out-of-range`,
`unknown-table-out-of-range` (table A or C, whose records are uninterpreted),
`wave-format-mismatch`, and `loop-start-after-end`. A table with a zero count
is not read, so its offset is not checked.

## Unknown

- The meaning of the SEDB flags and the u16 at stream-header offset 0x1E.
- The client use of the table C record fields other than the byte at 0x0D.
- The meaning of sound entry flag bits 0 to 6 and 9, and of the entry byte at
  0x0E.
- The purpose of the files without streams. The client creates no sound for
  their single entry on the traced path.
- The codec 6 head fields at 0x03 and 0x04, which have no reader in the traced
  client code. The purpose of the field at 0x08 is inferred only.
- The playback of the one codec 6 stream whose loop start is after its end.
- The `MARK` chunk field at 0x0C, and any use of the chunk on codec 12
  streams.
