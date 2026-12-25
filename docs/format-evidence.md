# Format evidence

Byte-layout evidence behind the parsers in `src/formats`, with the retail
citation for every claim. A layout with no page here is not a claim this
repository makes.

[Documentation index](README.md)

## Evidence pages

- [SEDB, RES, and resource paths](formats/sedb-res.md)
- [SSCF sound containers](formats/sscf.md)
- [SSD documents, sheets, and scrambled XML](formats/ssd-sheet.md)
- [Fixed-control diagnostics and phrase lookup](formats/fixed-control.md)
- [SQEX containers](formats/sqex.md)
- [Configuration files](formats/configuration.md)
- [Static-actor SAN records](formats/staticactor-san.md)
- [RegionResourceData row words, native names, size equality and auxiliary keys](formats/region.md)
- [Bitmap font container (fdt)](formats/fdt.md)
- [Lua paths, LPB wrappers, and Lua 5.1](formats/lua-lpb.md)
- [GTEX fields and PWIB segments](formats/gtex-pwib.md)
- [Bounded WRB model inspection](formats/wrb-model.md)
- [World layout: MapLayout and lyb](formats/world-layout.md)
- [Zone geometry export](formats/zone-geometry.md)
- [Experimental PHB collision authoring](formats/phb-collision.md)

## How a fact gets here

- A layout is established against retail Final Fantasy XIV 1.23b data. A
  published layout or field name from an external project is only a lead; it
  becomes a claim only when retail evidence establishes it
  (`docs/source-and-data-policy.md`).
- A fact established in another repository is promoted with a
  `repository:path` citation naming the source file. Record an immutable
  revision or digest when exact version or byte identity matters, and add a
  local test when behavior is claimed. This repository owns the promoted copy.
  There is no automated freshness promise.
- Observation dates in a citation are reference data and are kept verbatim.
  They identify the client revision the reading was taken from.
- A field this project has not resolved is named as unresolved and its
  bytes are preserved, never dropped.

## What this repository does not claim

The `partial` read and export statuses for `sedb` and `res` in
`data/support-matrix.json` cover bounded container enumeration and exact
direct-root payload materialization. The [SEDB/RES contract](formats/sedb-res.md#exact-payload-materialization)
owns the accepted spans and refusal rules. Outside this claim:


- payload interpretation for any subtype. A non-composite container's
  payload is one opaque span with a digest;
- the meaning of `unknownA` and `flags` outside the subtypes whose
  version and endian consumers [the SEDB/RES page](formats/sedb-res.md)
  cites, and the directory `kind` values. The values are carried into the
  report;
- non-SEDB layouts remain outside the SEDB/RES claim. GTEX has its own
  loader-backed reader and PWIB reports two loader-bounded segments without
  treating its SEDB prefix as a standalone child. Its separately documented
  selected RES/txb path resolves one DXT1 surface against the second span;
  MapLayout, zero-filled, and
  unrecognized files still fail with `bad-magic`. MapLayout has its own
  explicit `--as map-layout` reader. RegionResourceData has its
  own bounded structural reader;
- the `wrb` chunk tree, model, mesh, skeleton, and texture layouts, which are
  outside this support claim;
- recursive extraction of nested subresource payloads. The `inspect`
  document remains a structural report: it carries spans, counts, and
  digests, never payload bytes.

The `supported` read and export statuses for `ssd-sheet` cover the schema
document, the data stack, binary16 values, the bounded `xtx/quest` trailing omission, and
install-root linking. Public whole-directory cases exercise explicit links,
sparse rows, absent triples, missing trailing values, duplicate logical
cells, and malformed resource sets. Authored CSV oracles check the same
generated trees, while normalized reports retain only counts and digests.
The frozen-target census and output comparison are recorded in the
[SSD contract](formats/ssd-sheet.md#static-sheet-csv-export).
These statuses do not establish private conformance parity. Outside the
accepted format boundary:

- any column type beyond the ten the 1.23b documents declare. A type with
  no width established against retail data is refused with
  `unknown-column-type` rather than given an invented width. The
  vocabulary is closed against the install: no block in any of the 806
  documents names a type outside it;
- the meaning of `mode`, `cache`, and `type`. They remain verbatim
  attributes. The exporter does use `column_max`, `column_count`, and
  `index` to assemble the CSV view.

The frozen install omits all three resources for 195 Chinese definitions.
The exporter counts and skips wholly absent triples, retaining their
declared columns in the CSV header. A partially present triple fails.
Direct cataloging and the comparison corpus both confirm that the complete
triples are absent rather than reachable through another path.

The `supported` rich-string read contract covers framing, all 27 code
names, bounded prefix expressions, unknown tokens, and malformed input.
Its separately supported text export retains literal text and exact raw
tokens through CSV escaping, including tokens whose expressions fail.
The [rich-string contract](formats/ssd-sheet.md#rich-string-read-and-text-export-contract)
owns the grammar, public coverage, and limits. Structural JSON remains a
report. The `0xF1` token-length form still rests on one retail occurrence;
synthetic coverage adds no retail confidence or `verified` claim.

The `verified` read and write statuses for `scrambled-xml` cover the
container and nothing above it. The encoder derives key A from the encoded
body length and key B as `(~((a + 1) >> ((a / 3) & 3))) & 0xFFFF`, where
`a` is key A widened to `u32` before addition. A first-hand census of all
799 retail scrambled documents in the 1.23b install found 799 matches and
zero mismatches, and `validate` re-encodes all 799 byte for byte. Public
round-trip cases cover each encoded-length residue and a foreign key, and a
private case re-encodes a retail master. The [container contract](formats/ssd-sheet.md#the-encoder)
defines encoding and byte-exact validation. The decoder keeps recovering
key B from known plaintext and reports whether it matches the derivation
without refusing a different key. Specifically not handled:

- a scrambled resource whose plaintext does not open on a byte order mark
  and `<?xml`. The key recovery has nothing to stand on there, and such an
  input is refused with `bad-magic` rather than decoded on a guess. Two
  resources in the install take that path;
- the document's meaning. The container hands plain bytes to `xml` and
  `ssd`, and every claim about what a document says belongs to those rows.

The `verified` read status for `sqwt` covers the container and the shape
of the document inside it. Specifically not handled:

- what the widget markup means. Not one of the 117 element names or 279
  attribute names is interpreted. They are counted and named in a census
  and nothing more. A widget document model, if it is ever wanted, is its
  own row;
- entity expansion. An ampersand run is carried verbatim, so `&amp;` stays
  five characters and the text a caller reads back is the text the file
  holds;
- what the reserved word at 0x04 is for. It is zero in all 1155 containers
  and is required to be zero, which is a recognition rule and not a
  reading;
- the `GTEX` and `SPKL` files stored in the same directory. They are
  refused by signature; neither is covered by this support claim;
- writing. `write` stays `none`: the encoder exists so the decode can be
  round-tripped in this crate's own tests, and a write claim needs
  round-trip fixtures of its own;
- a container whose base name is not the one it is stored under. The key
  is the name, so a renamed file is unreadable, and the reading reports the
  name it used rather than guessing at another.

The `supported` export statuses for `sqwt` and `scrambled-xml` cover the exact
decoded document bytes accepted by those readers. Public synthetic extract
cases and CLI tests exercise preservation and verification through the
[resource extraction contract](resource-extraction.md). Export does not
interpret widget or SSD content, and the existing private read cases do not
establish a `verified` export claim.

The `partial` read statuses for `config-sys`, `config-pad`, `config-lng`, and `config-rgn` cover the shape and nothing above it:

- no field's meaning. A word is carried with its offset and its value and
  nothing is named, because one sample cannot fix a meaning;
- the leading word is called a format stamp on the executable evidence
  above and is not otherwise interpreted, and the parser does not require
  it to be either of the two observed values;
- a printable run is counted, never treated as a string field. Four of the
  five runs the two grids carry are not text;
- `config.rgn` is five bytes carried whole, with no field at all. There is
  no malformed input for it, because every byte string is a valid body;
- what a file the client has never written looks like. Everything here
  rests on one sample of each, which is why these rows are `partial` and
  not `supported` however complete the round trip is.

The `supported` write statuses for the same four rows cover the round trip and nothing above it:

- a file this tool wrote after a value was changed has never been through
  the client. `verified` waits on that;
- nothing validates a value. A word the client would reject is written
  back exactly as a caller set it, because this project does not know
  which values it would reject.

## Open questions

- what any field of the configuration files means; a differential experiment
  against `ffxivconfig.exe` could establish that;
- whether the client accepts a configuration file this tool wrote after a
  value was changed;
- what the `user/` subtree's 34 obfuscated `.cmb` files hold, and under
  what scheme;
- what the SQEX reserved word at 0x04 is for;
- why the client enciphers UI markup under a per-file key at all, when the
  key is the file's own name and is therefore no secret;
- what the two documents that are not well-formed XML - bare ampersands in
  `stafflist.xml`, an unbound attribute prefix in `Staffroll.form` - imply
  about the client's own reader;

- why the final-byte correction belongs to one encoded-length residue
  rather than to odd lengths, which is what the shape of the two word
  passes suggests it should;
- why the Chinese `xtx/quest` schema declares one trailing string that none
  of its 639 rows stores;
- what names the 10 string-stream resources no document references;
- why 57 duplicate logical cells disagree across language definitions;
- whether the 0xF1 length escape means anything other than the reading
  that closes the one token carrying it;
- what `mode`, `cache`, `type`, and the `index` list select.

The promoted SEDB and RES evidence leaves these questions open:

- the meaning of SEDB `unknownA` and `flags`;
- what PHB, mtb, vins, and leaf put in the 0x10 field instead of a
  container size, and what bounds their real payloads;
- what the overlapping trailing region of a RES directory describes;
- whether the RES directory `kind` is the payload alignment exponent that
  file data suggests;
- what `unknownB` points at, and whether it is always relative to 0x40;
- whether a top-level container ever legitimately leaves trailing bytes.
  The parser preserves them as trailing entries either way.

See the [documentation index](README.md) for the support-matrix page that
records these status claims.
