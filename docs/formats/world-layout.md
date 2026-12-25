# World layout: MapLayout and lyb

[Documentation index](../README.md) | [Format evidence index](../format-evidence.md)

A MapLayout resource holds a resource table and an embedded SEDB `lyb`
scene graph. `xivl export-zones` reads both to resolve placed collision
resources. [Zone geometry](zone-geometry.md) describes transform composition
and export behavior.

## First-hand retail observations

source: retail FFXIV 1.23b client install (game.ver 2012.09.19.0001),
all files under `data/` carrying `MapLayoutResourceData` at offset 0.
Reproduce with:

```bash
python tools/research/census_layout.py --client-root <install>
```

That command is research only. It makes no support claim, never runs in
CI, requires an explicit `--client-root`, and prints structural counts,
offsets, short class/tag vocabulary, and resource identities rather than
client bytes or bulk text.

The exemplar is `data/29/D9/00/01.DAT`, resource `0x29D90001`, 1197104
bytes, SHA-256
`bc40d7ff57ab8998978532cce4564e2488ed81d6d10b8f7ede3e1586b0b26523`.
Counts below cover the install unless identified as exemplar counts.

## Discovery and outer header

The census found 287 files with the magic at offset 0. They occur under
top-level `data/` directories `03`, `25`, `28`, `29`, `2B`, `61`, `72`,
`7F`, `89`, `8B`, `8C`, `92`, `A0`, and `AB`. A reader locates a layout
by resource id using the [resource path mapping](sedb-res.md#resource-id-to-dat-path).
`xivl export-zones` accepts `--layout <resource-id>`.

All integer fields are little-endian. Offsets in this table are file-relative.

```text
0x00  char[24] magic        "MapLayoutResourceData", padded with zeros
0x18  char[8]  version      "1.1.0" on all 287 layouts
0x20  u32      sceneOffset  embedded SEDB lyb start
0x24  u32      entryCount   number of resource-table rows
0x28  byte[24] reserved     zero on all 287 layouts
0x40  ...      rows         entryCount rows, 32 bytes each
```

On all 287 layouts, `0x40 + 32 * entryCount == sceneOffset` and
`sceneOffset + SEDB totalSize == file size`. The exemplar has 1227 rows,
a scene at `0x99A0`, and a SEDB extent of 1157776 bytes.

## Resource-table rows

Offsets here are relative to each row.

```text
+0x00  char[16] name        resource key or marker name
+0x10  char[4]  typeTag     empty for marker rows
+0x14  u32      resourceId  zero for marker rows
+0x18  u32      unknown     not read by the client row reader
+0x1C  u32      reserved    zero on all rows
```

All 1622 marker rows have an empty tag, resource id 0, and zeros at
`+0x18` and `+0x1C`. The 50244 resource rows have these `+0x18` values:

| Value | Rows |
|---|---:|
| `2` | 13963 |
| `0x102` | 35548 |
| `0x302` | 733 |

The client row reader neither reads nor keeps `+0x18` or `+0x1C`
(`xivl-decomp:docs/resource/map-layout-open-fields.md`, "Resource row
`+0x18`"). The authored meaning of the three values is unknown.

The tag and referenced SEDB subtype agree with this table. Nine tags are
their subtype reversed, ignoring case. `brt` names a RES container.
Of the references, 8596 are PWIB-wrapped and 41648 are direct.

| Type tag | Referenced subtype | Rows | Exemplar rows |
|---|---|---:|---:|
| `bhp` | `PHB` | 9934 | 262 |
| `brt` | `RES` | 16114 | 529 |
| `btm` | `mtb` | 882 | 5 |
| `bxt` | `txb` | 10333 | 145 |
| `fael` | `leaf` | 1326 | 29 |
| `fcss` | `SSCF` | 1871 | 25 |
| `ffev` | `veff` | 1326 | 29 |
| `ldmv` | `vmdl` | 3459 | 73 |
| `sniv` | `vins` | 1335 | 29 |
| `xetv` | `vtex` | 3664 | 71 |

The exemplar also has 30 marker rows.

## VFX dependency groups

Each of the 1335 `BaseObjects/VFX/VFXBaseObject` records has an object name
that matches exactly one marker row in its MapLayout resource table. Its
dependency group is the sequence after that marker, ending at the next marker
or the end of the table. The census checks the declared VFX shape before
reading the three string references.

Each populated string matches one row by name and type tag within the group.
A layout-wide lookup by the same pair can find multiple rows.

| String field | Type tag | Populated fields | Unique within group | Multiple rows across layout |
|---|---|---:|---:|---:|
| `+0x18` | `sniv` | 1335 | 1335 | 1293 |
| `+0x1C` | `fael` | 1326 | 1326 | 1229 |
| `+0x20` | `ffev` | 1326 | 1326 | 53 |

The `vfx_*` counts from the [layout census](#first-hand-retail-observations)
report this file structure over all 287 layouts. The selected rain
definition's resource joins are also recorded in
`xivl-decomp:docs/resource/limsa-rain-presentation.md`, section
"Authored DrawEnv and rain definitions".

## lyb payload and object list

The payload base is `SEDB start + headerSize`; the
[SEDB header](sedb-res.md#sedb-container-header) supplies `headerSize`.
References are payload-relative `u32` values. Zero is null.

```text
+0x00  char[4] tag                  "lyb", zero-padded
+0x04  u32     size                 equals SEDB totalSize on all 287
+0x08  u32     unknownA             two u16 counts, described below
+0x0C  u32     unknownB             includes +0x0D flags / +0x0E variant
+0x10  u32     nodeTypeTableOffset  start of node-type rows
+0x14  u32     objectListOffset     0x18 on all 287
+0x18  u32[]   object list          ends at nodeTypeTableOffset
```

The low `u16` of `unknownA` is the node-type row count and the high `u16` is
the object-list entry count
(`xivl-decomp:docs/resource/map-layout-open-fields.md`, "lyb payload `+0x08`").
The exemplar's `0x15000036` gives 54 rows and 5376 entries. This is a payload
word, distinct from the SEDB header's field of the same name. The `unknownB`
word was `0x00020004` on all 287 layouts. Its `+0x0D` flags and `+0x0E` variant
are described under [serialized binding inputs](#serialized-binding-inputs). The
client's relocation routines and their dispatcher read neither byte `+0x0C` nor
byte `+0x0F`, as the same `xivl-decomp` section records.

The root is the first object-list entry. On all 287 layouts, the entries
after it equal the root's child array. All 496068 object-list entries
begin a declared node.

## Node declarations

The node-type table runs to its first field list. Each row is 16 bytes:

```text
+0x00  u32 extentRef     reference to an extent record
+0x04  u32 fieldListRef  reference to field descriptors
+0x08  u32 extentCount   1 on all 12461 rows
+0x0C  u32 fieldCount    number of descriptors

extent record:
+0x00  u32 dataOffset    first node
+0x04  u32 nodeCount     number of nodes
+0x08  u32 nodeSize      byte stride and node width

field descriptor, 4 bytes:
+0x00  u16 offset        field offset within the node
+0x02  u16 kind          0: generic reference, 2: string reference
```

The reader reports `extentCount` but reads only the first extent record.

For the classes decoded on this page, descriptors list reference fields,
not inline scalars. The census counted
26875 kind-0 descriptors and 17093 kind-2 descriptors, with no other kind.
Declared extents overlap in 434 places: 287 overlaps of 12 bytes and 147
of 8 bytes. Their meaning is unresolved.

## Objects and classes

The class-bearing object prefix and class-node shape are:

```text
object prefix:
+0x00  u32 id
+0x04  u32 class-node reference
+0x08  u32 name string reference

class node, 0x14 bytes; descriptors (4,0)(8,2)(16,0):
+0x00  u32 class id
+0x04  u32 reference field          meaning unresolved
+0x08  u32 path string reference
+0x0C  u32 word                     meaning unresolved
+0x10  u32 parent class reference
```

The client takes the class ID from `+0x00` and tests a class path by comparing
`+0x08` and following `+0x10`
(`xivl-decomp:docs/resource/bgchip-model-binding.md`, "LYB relocation and
attachment").

For all 7568 class nodes, the parent reference is null or names a declared
class node. Every node in each of the 7339 class-bearing types tested
references the same class node. The object list includes 9027 objects
without a class reference.

There are 37 declared class paths, of which 32 have instances:

| Class path | Instances |
|---|---:|
| `BaseObjects/Attribute/AttributeBaseObject` | 9938 |
| `BaseObjects/BG/BGChipBaseObject` | 3745 |
| `BaseObjects/BG/BGPartsBaseObject` | 12403 |
| `BaseObjects/BG/ResourceReferenceObject` | 287 |
| `BaseObjects/Camera/CameraBaseObject` | 3 |
| `BaseObjects/CollisionBox/CollisionBoxBaseObject` | 541 |
| `BaseObjects/CubeMap/CubeMapBaseObject` | 148 |
| `BaseObjects/DrawEnvObjects/Wind/WindBaseObject` | 197 |
| `BaseObjects/EnvironmentMapDrawEnv/EnvironmentMapDrawEnvObject` | 2077 |
| `BaseObjects/Light/LightBaseObject` | 5193 |
| `BaseObjects/Light/LightSetObject` | 1561 |
| `BaseObjects/PositionMarker/PositionMarkerBaseObject` | 361 |
| `BaseObjects/SE/SEBaseObject` | 5939 |
| `BaseObjects/ScreenEnv/ScreenEnvBaseObject` | 1555 |
| `BaseObjects/TimeLine/TimeLineBaseObject` | 4185 |
| `BaseObjects/TriggerBox/TriggerBoxBaseObject` | 115 |
| `BaseObjects/VFX/VFXBaseObject` | 1335 |
| `DrawEnvObjects/DrawEnv/DrawEnvObject` | 1654 |
| `DrawEnvObjects/Fog/FogObject` | 1835 |
| `MiscObjects/LaySettings/LaySettingsObject` | 287 |
| `MiscObjects/TargetViewerSettings/TargetViewerSettingsObject` | 287 |
| `RefObjects/InstanceObject` | 392915 |
| `RefObjects/SharedFolder/DivideMap/BlockLinkObject` | 2310 |
| `RefObjects/SharedFolder/DivideMap/DivideMapFolderObject` | 22113 |
| `RefObjects/SharedFolder/SharedFolderObject` | 102 |
| `RefObjects/UnitTree/UnitTreeObject` | 11930 |
| `ScreenEnvObjects/Blur/BlurObject` | 297 |
| `ScreenEnvObjects/ColorCorrection/ColorCorrectionObject` | 297 |
| `ScreenEnvObjects/Glare/GlareObject` | 1566 |
| `ScreenEnvObjects/Latitude/LatitudeObject` | 3 |
| `ScreenEnvObjects/Shadow/ShadowObject` | 1565 |
| `ScreenEnvObjects/VolumetricLight/VolumetricLightObject` | 297 |

### Declared shapes

Each class with instances has one declared shape across the layouts that
contain it, except `BaseObjects/TimeLine/TimeLineBaseObject`. Descriptors
below are exact `(offset,kind)` sets from the census.

| Class path | Node size | Descriptors |
|---|---|---|
| `BaseObjects/Attribute/AttributeBaseObject` | `0x2C` | `(0x4,0),(0x8,2),(0x14,0),(0x1c,0),(0x24,2)` |
| `BaseObjects/BG/BGChipBaseObject` | `0x54` | `(0x4,0),(0x8,2),(0x14,0),(0x20,2),(0x24,2),(0x28,0),(0x2c,2)` |
| `BaseObjects/BG/BGPartsBaseObject` | `0x54` | `(0x4,0),(0x8,2),(0x14,0),(0x20,2),(0x24,2),(0x28,0),(0x2c,2)` |
| `BaseObjects/BG/ResourceReferenceObject` | `0x18` | `(0x4,0),(0x8,2),(0x10,2),(0x14,0)` |
| `BaseObjects/Camera/CameraBaseObject` | `0x40` | `(0x4,0),(0x8,2)` |
| `BaseObjects/CollisionBox/CollisionBoxBaseObject` | `0x14` | `(0x4,0),(0x8,2)` |
| `BaseObjects/CubeMap/CubeMapBaseObject` | `0x18` | `(0x4,0),(0x8,2),(0x14,2)` |
| `BaseObjects/DrawEnvObjects/Wind/WindBaseObject` | `0x28` | `(0x4,0),(0x8,2),(0x14,0),(0x1c,2),(0x20,0)` |
| `BaseObjects/EnvironmentMapDrawEnv/EnvironmentMapDrawEnvObject` | `0x1C` | `(0x4,0),(0x8,2),(0x14,0)` |
| `BaseObjects/Light/LightBaseObject` | `0x50` | `(0x4,0),(0x8,2)` |
| `BaseObjects/Light/LightSetObject` | `0x1C` | `(0x4,0),(0x8,2),(0x10,0),(0x18,0)` |
| `BaseObjects/PositionMarker/PositionMarkerBaseObject` | `0x18` | `(0x4,0),(0x8,2)` |
| `BaseObjects/SE/SEBaseObject` | `0x24` | `(0x4,0),(0x8,2),(0x14,2),(0x1c,0)` |
| `BaseObjects/ScreenEnv/ScreenEnvBaseObject` | `0x3C` | `(0x4,0),(0x8,2),(0x14,0),(0x18,0),(0x1c,0),(0x20,0),(0x24,0),(0x28,0),(0x2c,0),(0x30,0),(0x34,0),(0x38,0)` |
| `BaseObjects/TimeLine/TimeLineBaseObject` | `0x24` | `(0x4,0),(0x8,2),(0x14,0),(0x1c,0),(0x20,2)` |
| `BaseObjects/TimeLine/TimeLineBaseObject` | `0x28` | `(0x4,0),(0x8,2),(0x14,0),(0x1c,0),(0x20,2)` |
| `BaseObjects/TriggerBox/TriggerBoxBaseObject` | `0x14` | `(0x4,0),(0x8,2)` |
| `BaseObjects/VFX/VFXBaseObject` | `0x28` | `(0x4,0),(0x8,2),(0x18,2),(0x1c,2),(0x20,2)` |
| `DrawEnvObjects/DrawEnv/DrawEnvObject` | `0x3C` | `(0x4,0),(0x8,2),(0x10,0),(0x18,0),(0x20,0),(0x24,0),(0x28,0),(0x30,0)` |
| `DrawEnvObjects/Fog/FogObject` | `0x18` | `(0x4,0),(0x8,2),(0x10,0)` |
| `MiscObjects/LaySettings/LaySettingsObject` | `0x70` | `(0x4,0),(0x8,2),(0x1c,2),(0x4c,0),(0x50,0),(0x54,0),(0x5c,0),(0x60,0)` |
| `MiscObjects/TargetViewerSettings/TargetViewerSettingsObject` | `0x10` | `(0x4,0),(0x8,2)` |
| `RefObjects/InstanceObject` | `0x40` | `(0x4,0),(0x8,2),(0x10,0),(0x2c,0),(0x30,0),(0x34,0),(0x3c,0)` |
| `RefObjects/SharedFolder/DivideMap/BlockLinkObject` | `0x18` | `(0x4,0),(0x8,2),(0x10,0)` |
| `RefObjects/SharedFolder/DivideMap/DivideMapFolderObject` | `0x70` | `(0x4,0),(0x8,2),(0x10,0),(0x18,0),(0x50,0),(0x58,0),(0x64,0)` |
| `RefObjects/SharedFolder/SharedFolderObject` | `0x1C` | `(0x4,0),(0x8,2),(0x10,0),(0x18,0)` |
| `RefObjects/UnitTree/UnitTreeObject` | `0x50` | `(0x4,0),(0x8,2),(0x1c,0),(0x20,0),(0x24,0),(0x2c,2),(0x30,0)` |
| `ScreenEnvObjects/Blur/BlurObject` | `0x30` | `(0x4,0),(0x8,2)` |
| `ScreenEnvObjects/ColorCorrection/ColorCorrectionObject` | `0x40` | `(0x4,0),(0x8,2)` |
| `ScreenEnvObjects/Glare/GlareObject` | `0x3C` | `(0x4,0),(0x8,2),(0x28,0)` |
| `ScreenEnvObjects/Latitude/LatitudeObject` | `0x18` | `(0x4,0),(0x8,2)` |
| `ScreenEnvObjects/Shadow/ShadowObject` | `0x70` | `(0x4,0),(0x8,2)` |
| `ScreenEnvObjects/VolumetricLight/VolumetricLightObject` | `0x70` | `(0x4,0),(0x8,2)` |

The timeline `0x28` shape covers 4170 nodes in 265 layouts. Its `0x24`
shape covers 15 nodes in `0x25B10002`, `data/25/B1/00/02.DAT`, 99888
bytes, SHA-256
`7e3b84f59250f4559882763390415ec4ce9b941392f40d9e05cb1b1b028bcd5c`.

Unit-tree child and group declarations have these shapes:

| Node | Size | Descriptors | Nodes | Counting basis |
|---|---|---|---:|---|
| Child | `0x30` | `(0xc,0),(0x10,0),(0x14,2),(0x18,0),(0x20,0)` | 41471 | Every node in child-shaped declared node types |
| Group | `0x30` | `(0xc,0),(0x10,0),(0x14,0),(0x1c,2),(0x20,0)` | 2053 | Distinct groups reached from unit trees |

All 2053 groups reached from unit trees use the five-descriptor group
shape. A separate `0x30`-wide node type has the nine-descriptor set
`(0,0)(8,2)(0xC,2)(0x10,2)(0x14,0)(0x1C,2)(0x20,2)(0x24,2)(0x28,2)`.
It holds 117124 nodes in 154 layouts. No group reached from a unit tree
uses that declaration. The node is the property record of a BGParts or BGChip
instance. The record fields are in
`xivl-decomp:docs/resource/map-layout-open-fields.md`, "Nine-descriptor
node: BG instance property". In the exemplar, 24 child descriptors of other
classes also reference the type, with no traced reader.

The same section shows that record `+0x14` references a list of `0x20`-byte
placements and `+0x18` holds their count. When bit 5 of byte `+0x06` is set, the
client builds one model matrix per placement from the translation at `+0x00` and
three floats through each of the references at `+0x0C` and `+0x10`. The zone
reader does not read this list or its count. It emits no object for a BGParts or
BGChip base, so these placements are absent from its placement counts and from
`export-zones` output.

## Fields consumed by the zone reader

The [zone reader](../../src/formats/src/zone.rs) consumes the following
fields. Translation is inline `f32[3]`. Rotation and scale fields are
references to 16-byte `f32x4` pool records, whose first three lanes the
reader uses. A null rotation reference gives zero rotation; a null scale
reference gives unit scale. List references and counts below describe
contiguous declared node runs.

```text
object prefix:
+0x04  u32    class-node reference used for class dispatch
+0x08  u32    name string reference used for LaySettings and the root

class node:
+0x08  u32    path string reference used for class dispatch

InstanceObject:
+0x20  f32[3] translation
+0x2C  u32    rotation reference
+0x30  u32    scale reference
+0x34  u32    child list reference
+0x38  u32    child count
+0x3C  u32    base reference

UnitTreeObject:
+0x10  f32[3] translation
+0x1C  u32    rotation reference
+0x20  u32    scale reference
+0x24  u32    group list reference
+0x28  u32    group count
+0x30  u32    child list reference
+0x34  u32    child count

unit-tree child:
+0x00  f32[3] translation
+0x0C  u32    rotation reference
+0x10  u32    scale reference
+0x18  u32    base reference

group:
+0x00  f32[3] translation
+0x0C  u32    rotation reference
+0x10  u32    scale reference
+0x14  u32    sub-group list reference
+0x18  u32    sub-group count
+0x20  u32    child run reference
+0x24  u32    child count

LaySettingsObject:
+0x40  f32[3] translation used for the zone transform
+0x4C  u32    rotation reference used for the zone transform
+0x50  u32    scale reference used for the zone transform

AttributeBaseObject:
+0x24  u32    resource-key string reference

CollisionBoxBaseObject:
+0x0C  u32    classification word; bytes described under field observations
```

The census observes these additional fields, which the zone reader does
not consume:

```text
unit-tree child:
+0x14  u32    name string reference

group:
+0x1C  u32    name string reference
+0x28  u32    group ID
+0x2C  u32    flags; bits 0 and 1 are read by the client

BGPartsBaseObject and BGChipBaseObject:
+0x14  u32    material-list reference
+0x18  u32    material count
+0x20  u32    resource-key string reference
+0x30  f32    near visibility range
+0x34  f32    far visibility range
+0x38  u8     draw layer selector
+0x39  u8     flags
+0x3C  f32[3] low box corner, inferred
+0x48  f32[3] high box corner, inferred

DivideMapFolderObject:
+0x10  u32    member-list reference (array of slot-node references)
+0x14  u32    member count
+0x30  f32[3] low box corner
+0x40  f32[3] high box corner
+0x50  u32    name-list reference (array of string references)
+0x54  u32    name count

SharedFolderObject:
+0x10  u32    member-list reference (array of slot-node references)
+0x14  u32    member count

BlockLinkObject:
+0x10  u32    string-reference list
+0x14  u32    string count
```

Material entries are 12 bytes each; their first word is a key string
reference. The client derives a block's bounding box from the folder pair
(`xivl-decomp:docs/resource/layout-block-activation.md`, "Folder registration").
The BG box interpretation is inferred.
The client uses LaySettings `+0x3C` as the manager radius, described under
[field observations](#field-observations).

## Serialized binding inputs

The instruction observations in
`xivl-decomp:docs/resource/bgchip-model-binding.md`, sections "LYB relocation
and attachment" and "UnitTree child creation and admission source", and
`xivl-decomp:docs/resource/attribute-resource-and-scene-binding.md`, section
"Placed setup flags and group byte", establish these serialized inputs.
Both cite retail `ffxivgame.exe`, SHA-256
`9341f2b4567440b310a4d494f5cc5599ca334ba51c8042247317ff466492f2e9`.

| Record | Field | Evidenced consumer meaning |
|---|---|---|
| LYB payload | byte `+0x0D` | Bit 0 records relocation state |
| LYB payload | byte `+0x0E` | Relocation variant selector |
| Node-type row | u32 `+0x08` | Extent count |
| Class node | u32 `+0x00` | Creator lookup ID |
| InstanceObject | reference `+0x10` | Property record of a direct BGParts or BGChip instance (`xivl-decomp:docs/resource/map-layout-open-fields.md`, "Nine-descriptor node: BG instance property") |
| InstanceObject | byte `+0x14` | Bit 1 is tested before the manager's instance-creation call. The block placement route does not test it (`xivl-decomp:docs/resource/layout-block-activation.md`, "State-1 placement callback") |
| InstanceObject | byte `+0x14` | Bits 0 and 2 supply the instance's own initial visible and setup admission inputs (`xivl-decomp:docs/resource/limsa-rain-presentation.md`, "Later Weather placement and VFX setup") |
| Instance child descriptor, 12 bytes | reference `+0x00` | Property record of a matched BGParts or BGChip child (`map-layout-open-fields.md`, same section) |
| Instance child descriptor | byte `+0x04` | Bit 0 supplies the child's initial visible input unless a parent flag has already cleared it |
| Instance child descriptor | byte `+0x04` | Bit 2 supplies the child's initial setup admission input |
| Instance child descriptor | u32 `+0x08` | Child ID compared with child-record `+0x1C` |
| Child record, 48 bytes | reference `+0x18` | Child pointer read by the UnitTree creation path (`xivl-decomp:docs/resource/bgchip-model-binding.md`, "UnitTree child creation and admission source") |
| Child record | u32 `+0x1C` | Child ID used by that comparison |
| BGChip | reference `+0x20` | Primary `brt` request name |
| Attribute | reference `+0x24` | `bhp` request name |
| Attribute | byte `+0x28` | Raw shape-group input |

The native relocation helper reads field count and stride as low 16-bit
values. The reader retains its existing 32-bit count and stride validation.

The report does not join descriptor IDs to UnitTree children or apply
admission flags. Other nodes with the same 12-byte declaration are not
labeled as Instance child descriptors unless the placement walk reads them
from an InstanceObject array.

The selected layout `0x7F1F0000`, 9816 bytes, SHA-256
`c0a0e6128d36946ba32f8980ad80d39fd3aec990f3fc8a18742bbd8851a76b48`,
matched the decomp document's identity and its group byte 1 at file `0x1DF4`.

Inspection reports raw bytes, IDs and payload-relative references with
absolute node spans and digests. Class IDs are reported only for extents
reached by class references, since root-folder records share their declaration.
Binding inspection visits only nodes read by the existing placement walk
and skips fields it cannot resolve, preserving the reader's acceptance.
It does not dereference the reported BGChip key, mask the group byte,
join descriptor IDs to placements, or change collision export.
It reports the flag bytes whole and assigns no meaning to their bits. It does
not decode either property reference.
These fields establish serialized inputs to conditional consumers, without
claiming layout selection, ownership, runtime setup, rendering or contact.

## Inspection and validation

`inspect <file> --as map-layout` and `validate <file> --as map-layout` run
the zone reader on one complete MapLayout resource. Selection is explicit:
automatic detection and `--as sedb` still refuse a MapLayout file with
`bad-magic`. The layout read is the one `export-zones` performs, and it
refuses the same layouts at the same absolute offsets. `export-zones` also
reads the referenced models and PHB hulls, which this reader does not.

Every count, offset, and reference is bounded by the payload. A reference
must name a declared node, a node run must lie inside its extent, strings
must be terminated UTF-8, and graph depth is limited. The reader also
requires:

- the zero-padded magic at offset 0 and a `0x40`-byte header;
- `0x40 + 32 * entryCount == sceneOffset`, inside the input;
- an SEDB container at `sceneOffset` with subtype `lyb\x00`;
- a payload tagged `lyb` whose `size` equals the SEDB `totalSize`;
- an object list of at least two entries and a non-empty node-type table
  of 16-byte rows, with every field list and declared extent inside the
  payload and every node size nonzero;
- the exact node shapes listed above for each class the reader dispatches:
  class nodes, LaySettings, InstanceObject and its `0x0C` child-descriptor
  record, UnitTree, the five-descriptor group, children of instances,
  unit trees, and groups, Attribute, and CollisionBox. The nine-descriptor
  `0x30` declaration is refused when it is reached as a group;
- an Attribute resource key that names a `bhp` or `brt` resource row.

The report retains:

- the header fields, with the reserved bytes as a span and digest;
- every resource-table row, with its span, type tag, resource id, and
  marker or resource kind. A row's name is a span and digest, and its
  `+0x18..+0x20` words are an unknown span;
- the lyb SEDB container, the payload span, `size`, and the `unknownA`
  and `unknownB` words as opaque spans;
- the object-list span, count, and root reference;
- every node-type row, with its descriptors, extent record, and the
  absolute span and digest of its declared nodes;
- raw relocation bytes, extent counts, and the class, InstanceObject,
  referenced child-descriptor, child, BGChip and Attribute fields listed
  under [serialized binding inputs](#serialized-binding-inputs). Existing
  opaque digests remain present and can overlap these reported fields;
- placement counts from the reader's walk, and bytes after the SEDB
  extent as a trailing entry.

Payload bytes outside these declarations, such as string and transform
pools, are covered by the payload digest rather than listed separately.
References keep their payload-relative values; spans are absolute. The
report carries no names, class paths, resource keys, transforms, or other
payload strings. Validation reports a parse check and marks round-trip as
not applicable.

This read is partial. It decodes only the placement fields and serialized
binding inputs listed above. It does not interpret the remaining opaque
fields, walk classes other than the dispatched ones, or export or write a
layout. A layout that uses a dispatched class with another shape is refused
rather than read.
Which layouts the client selects for a region is outside this reader;
`xivl-decomp:docs/resource/map-layout-selector.md` traces that selection.

The experimental [zone-project builder](../zone-project.md) changes only two
selected resource-ID fields after checking four unchanged placements. It
preserves all other layout bytes and does not provide a general serializer.

## Field observations

LaySettings `+0x3C` is the `f32` manager radius, which the client multiplies
by a scene scale (`xivl-decomp:docs/resource/layout-block-residency.md`, "Radius
scale"). It has this distribution:

| Value | Nodes |
|---|---:|
| `64.0` | 2 |
| `96.0` | 16 |
| `128.0` | 219 |
| `160.0` | 1 |
| `192.0` | 34 |
| `256.0` | 1 |
| `290.0` | 6 |
| `320.0` | 8 |

Group `+0x2C` is zero on 2023 nodes and 2 on 30. Group `+0x28` varies
and has no fixed sibling step.
`xivl-decomp:docs/resource/map-layout-open-fields.md`, "Group `+0x28` and
`+0x2C`", identifies `+0x28` as the group ID used by a lookup. A set bit 0 of
`+0x2C` clears the initial visibility byte of the direct children. Bit 1 feeds
the group admission check. That bit 1 marks a group that is absent by default is
an inference.

A named entry can override the bit 1 default.
`xivl-decomp:docs/resource/layout-scheduler-clips.md`, "Layout request 0x0064C000",
identifies the source of these entries as a layout request that carries a block
name, a group name, and a flag. Flag 0 leaves the group's children out and any
other value admits them. A scene operation and the s2c `0x00D9` map object path
both reach that request. With an empty block name the request stores no entry and
switches the whole layout. The group name is the string at group `+0x1C`. When it
is empty, the client uses a name of the unit tree.

On all 16148 BGParts/BGChip nodes, `+0x24` and `+0x2C` reference empty
strings and `+0x28` is null. These fields have these common values:

| Field | Observed value | Nodes |
|---|---|---:|
| BG `+0x30` | `0` | 15561 |
| BG `+0x34` | `0` | 8643 |
| BG `+0x38` word | `0x100` | 10713 |

`xivl-decomp:docs/resource/map-layout-open-fields.md`, "BG node
`+0x30..+0x3B`", identifies `+0x30` and `+0x34` as near and far visibility
ranges. The client replaces a value that is zero or less, or above a limit, with
that limit. Byte `+0x38` selects the draw layer. Byte `+0x39` holds flags: bit 0
gates the box read and bit 1 is a cull bit. No caller was found for the bit 3
accessor. The other bits and bytes `+0x3A` and `+0x3B` have no identified
accessor.

Attribute `+0x0C..+0x23` is zero on all 9938 nodes. Its `+0x28` word
has these values; only the low byte's shape-group input role is established:

| Value | Nodes |
|---|---:|
| `1` | 8405 |
| `16` | 1212 |
| `2` | 321 |

CollisionBox classification byte 2 (at `+0x0E`) is `0x02` on all 541
nodes. Byte 3 (at `+0x0F`) has the distribution below. The word at `+0x10` is
zero on all 541 nodes. `xivl-decomp:docs/resource/layout-shape-groups-and-flags.md`,
"CollisionBox classification word", identifies `+0x0D` as the shape kind,
`+0x0E` as the shape group, and the low three bits of `+0x0F` as shape
descriptor bits. Byte `+0x0C` has no traced reader. The shape creator does not
read the word at `+0x10` either
(`xivl-decomp:docs/resource/layout-object-creators.md`, "CollisionBox").

| Byte 3 | Nodes |
|---|---:|
| `0` | 19 |
| `2` | 45 |
| `4` | 348 |
| `5` | 16 |
| `6` | 113 |

| Shape kind `+0x0D` | Client shape |
|---|---|
| `0` | Box |
| `1` | Sphere |
| `2` | Capsule |
| `3` | Box with a thin Z extent |
| `4` | Hemisphere |
| Above `4` | None |

The zone reader keeps the raw word and emits a unit box for every CollisionBox.
It does not build the other client shapes.

PositionMarker `+0x0C..+0x17` is zero on all 361 nodes. A marker's position is
that of each placement that references it
(`xivl-decomp:docs/resource/layout-named-points-and-instance-lookup.md`, "The marker
object").
ResourceReference `+0x0C` is zero on all 287 nodes. SharedFolder `+0x18`
is null on all 102 nodes.

Among distinct transform pool records, the fourth lane is `0.0` in
275289 records and has bit pattern `0x00000001` in 270. Its meaning is
unresolved.

## Resource-key bindings

BGParts and BGChip keys at `+0x20`, Attribute keys at `+0x24`, and BG
material-list keys match a resource-row name in the same layout. All
27463 bindings resolve. They cover 21998 distinct layout/key pairs and
12595 distinct key strings across the install.

| Binding source | Row tags for the key | Bindings |
|---|---|---:|
| BGParts | `brt` | 10890 |
| BGParts | `bhp+brt` | 1513 |
| BGChip | `brt` | 946 |
| BGChip | `bhp+brt` | 2799 |
| Attribute | `bhp` | 5627 |
| Attribute | `bhp+brt` | 4311 |
| Material | `btm` | 1377 |

Class-bearing object names never match a resource-row name. They match
a marker-row name in 1335 observations.

## Graph cross-checks

The DivideMapFolder boxes are ordered on all 22113 nodes, and
the inferred BG boxes on all 16148 nodes: each low component is finite
and no greater than its corresponding finite high component.

All 392915 Instance base references reach a class-bearing node:

| Target class path | References |
|---|---:|
| `BaseObjects/Attribute/AttributeBaseObject` | 3081 |
| `BaseObjects/BG/BGChipBaseObject` | 1533 |
| `BaseObjects/BG/BGPartsBaseObject` | 230539 |
| `BaseObjects/CollisionBox/CollisionBoxBaseObject` | 5 |
| `BaseObjects/CubeMap/CubeMapBaseObject` | 582 |
| `BaseObjects/DrawEnvObjects/Wind/WindBaseObject` | 197 |
| `BaseObjects/EnvironmentMapDrawEnv/EnvironmentMapDrawEnvObject` | 2077 |
| `BaseObjects/Light/LightBaseObject` | 6426 |
| `BaseObjects/PositionMarker/PositionMarkerBaseObject` | 1764 |
| `BaseObjects/SE/SEBaseObject` | 3587 |
| `BaseObjects/TriggerBox/TriggerBoxBaseObject` | 16 |
| `BaseObjects/VFX/VFXBaseObject` | 190 |
| `RefObjects/UnitTree/UnitTreeObject` | 142918 |

The client has no creator for the serialized `CubeMapBaseObject` class ID. That
its nodes produce no runtime object is an inference
(`xivl-decomp:docs/resource/layout-object-creators.md`, "CubeMap").

All 38509 distinct BlockLink string-reference slots point to printable,
non-empty strings. DivideMapFolder members (416059 distinct slots) and
SharedFolder members (1723 distinct slots) reach an InstanceObject
through a 4-byte slot node with descriptor `(0,0)`.

For groups, 1546 non-null child runs lie inside the child-node extent and
outside the owning tree's child list. Another 507 runs are null. These
counts include nested groups.

Of 11930 unit trees, 14 carry a non-identity translation or scale. The
exemplar has 1001 unit-tree children, of which 156 have non-zero rotation.

The root object is named `<LaySettings name>/Test` on all 287 layouts.
There are 159 distinct LaySettings names. Names repeat across layouts,
so a name does not identify one layout. DivideMapFolder name lists
carry 123 distinct names.

## Client use of classes outside the reader

The zone reader does not decode these classes. The cited pages describe how the
client reads them.

| Class | Client reads | Source in `xivl-decomp` |
|---|---|---|
| `LightBaseObject` | Type, color, intensity, decay, cone, penumbra, radius, priority, `+0x20..+0x4B`, and byte `+0x10`, which gates `+0x48` | `docs/resource/zone-lighting-source-and-time-of-day.md`, "Node getters (V)" |
| `LightSetObject` | Member list `+0x10` and count `+0x14` | `docs/resource/layout-object-creators.md`, "Light and LightSet" |
| `EnvironmentMapDrawEnvObject` | Builds the runtime cube map object | `docs/resource/layout-object-creators.md`, "CubeMap" |
| `DrawEnvObject` | Cube map reference `+0x28`. The fog, light set, and ScreenEnv references at `+0x20`, `+0x24`, and `+0x30` are identified from the files | `docs/resource/zone-lighting-source-and-time-of-day.md`, "Cube object reference" and "DrawEnv node references" |
| `WindBaseObject` | Entry list `+0x14`, count `+0x18`, fallbacks `+0x20` and `+0x24` | `docs/resource/layout-object-creators.md`, "Wind" |
| `SEBaseObject` | Sound record `+0x1C`, type byte `+0x20`, bit 0 of byte `+0x21` | `docs/resource/layout-sound-objects.md`, "SE base object" |
| `TimeLineBaseObject` | Scheduler blob `+0x14`, size `+0x18`, property reference `+0x1C` | `docs/resource/timeline-scb-resource-binding.md`, "Attached source and cache lookup", and `docs/resource/timeline-weather-condition.md`, "Entry and record-view boundary" |
| `TriggerBoxBaseObject` | Shape kind `+0x0D`, flag bits `+0x0E` | `docs/event/trigger-box-volume-and-producer.md`, "Volume" |
| `BlockLinkObject` | Block names `+0x10` and count `+0x14` | `docs/resource/layout-object-creators.md`, "BlockLink" |

`xivl-decomp:docs/resource/layout-scheduler-clips.md`, "Installed use", lists the
clip classes held by the timeline schedulers. The definition walk has no branch
for `ResourceReferenceObject` or `TargetViewerSettingsObject`. That the client
does not consume them is an inference
(`xivl-decomp:docs/resource/layout-object-creators.md`, "Classes with no reader").

## Open questions

- The authored meaning of resource-row `+0x18`, payload bytes `+0x0C` and
  `+0x0F`, and the other bits of payload `+0x0D`.
- Class node `+0x04` and `+0x0C`.
- Property-record bytes `+0x07` and `+0x2C` and strings `+0x08` and `+0x0C` of
  the nine-descriptor `0x30` node type.
- BG placement entry bytes `+0x14..+0x1F`, which the client's placement loop does
  not read.
- BG `+0x39` bit 3 and the bits and bytes without an accessor.
- Attribute `+0x29..+0x2B`, InstanceObject `+0x14` bits above 2, descriptor
  `+0x04` bit 1 and bits above 2, and descriptor IDs without a direct UnitTree
  child match.
- CollisionBox classification byte `+0x0C`.
- Whether an installed unit-tree group has the three-byte name that the s2c
  `0x00D9` path can pass.
- The fourth transform pool lane.
- Declared extent overlaps.
- Fields of the light, sound, VFX, timeline, trigger, camera, and environment
  classes that the pages cited above do not cover.
