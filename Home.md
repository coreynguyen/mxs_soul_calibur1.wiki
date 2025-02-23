# Soul Calibur 1 File Format Wiki

This page provides a technical breakdown of the known file structures in Soul Calibur 1 for both the **Dreamcast** and **Arcade** versions. It also gives a general overview of how you might build a parser to load the model data into a 3D program such as 3ds Max, Blender, or another environment.

---

## Table of Contents
1. [Dreamcast File Structure](#dreamcast-file-structure)
   - [High-Level Overview](#dc-high-level-overview)
   - [Header (DcSc2_t)](#dc-header-dcsc2_t)
   - [Sub Mesh (DcSc2_SubMesh_t)](#dc-submesh-dcsc2_submesh_t)
   - [Vertex (DcSc2_Vertex_t)](#dc-vertex-dcsc2_vertex_t)
   - [Triangle (DcSc2_Triangle_t)](#dc-triangle-dcsc2_triangle_t)
   - [Triangle Strip (DcSc2_TriStrip_t)](#dc-tristrip-dcsc2_tristrip_t)
   - [Bone Info (DcSc2_BoneInfo_t)](#dc-bone-info-dcsc2_boneinfo_t)

2. [Arcade File Structure](#arcade-file-structure)
   - [High-Level Overview](#arcade-high-level-overview)
   - [Main Mesh Struct (fmtSC1Mesh)](#arcade-main-mesh-fmtsc1mesh)
   - [Table1 (fmtSC1Mesh_Table1)](#arcade-table1-fmtsc1mesh_table1)
   - [Vertex (fmtSC1Mesh_Vertex)](#arcade-vertex-fmtsc1mesh_vertex)
   - [Polygon/Face Data (fmtSC1Mesh_Table3)](#arcade-polygonfmt-table3)
   - [Table4 (fmtSC1Mesh_Table4)](#arcade-table4-fmtsc1mesh_table4)

3. [How to Parse and Load Models](#how-to-parse-and-load-models)

---

## Dreamcast File Structure

### DC High-Level Overview

A typical Dreamcast Soul Calibur 1 model file (`.BIN`) contains:
- **Header** (DcSc2_t): High-level counts (vertex, normal), pointers to strip data, and submesh info.
- **Submesh Table** (array of DcSc2_SubMesh_t): Each entry describes a bone relationship, local transform, vertex offsets, etc.
- **Vertex Pool** (array of DcSc2_Vertex_t): Raw vertex data, possibly including a "command" flag and weighting info in the upper bits.
- **Triangle Strip Data** (array of DcSc2_TriStrip_t): Defines how vertices form triangles (or tristrips), plus UV data.
- **Bone Info** (array of DcSc2_BoneInfo_t): Additional metadata about bones (strings or angles/rotations).

#### DC Header (DcSc2_t)

| Offset (Hex) | Data Type  | Size (Bytes) | Name                              | Description                                                                  |
|--------------|------------|--------------|-----------------------------------|------------------------------------------------------------------------------|
| 0x00         | `char[20]` | 20           | **guid**                          | Some 20-byte identifier (not always meaningful text).                        |
| 0x14         | `uint16`   | 2            | **vertex_pool_count**            | Number of vertices in the global vertex pool.                                |
| 0x16         | `uint16`   | 2            | **normal_pool_count**            | Number of normals in the global normal pool.                                 |
| 0x18         | `uint32`   | 4            | **triangle_strip_table_pointer**  | Offset in the file to the start of triangle strip data.                      |
| 0x1C         | `uint16`   | 2            | **submesh_count**                | Number of submesh (bone) entries.                                            |
| 0x1E         | `uint16`   | 2            | **strip_count**                  | Number of triangle-strip groups.                                             |

---

#### DC Sub Mesh (DcSc2_SubMesh_t)

Each submesh is **32 bytes** and describes how a specific bone or transform references a chunk of vertices.

| Offset | Data Type  | Size | Name      | Description                                                         |
|--------|-----------|------|-----------|---------------------------------------------------------------------|
| 0x00   | `uint8`   | 1    | **bone_id0**   | Primary bone ID (often 0 for weapons or additional gear).           |
| 0x01   | `uint8`   | 1    | **bone_id1**   | Secondary bone ID (or higher-level parent).                         |
| 0x02   | `uint16`  | 2    | **unk011**     | Unknown, sometimes 0, might be flags or sub-type.                   |
| 0x04   | `uint32`  | 4    | **vert_addr**  | File offset to the submesh’s vertex data (DcSc2_Vertex_t).          |
| 0x08   | `uint32`  | 4    | **bone_addr**  | Pointer to bone data (often 0).                                     |
| 0x0C   | `uint16`  | 2    | **vert_count** | Number of vertices in this submesh.                                 |
| 0x0E   | `uint16`  | 2    | **norm_count** | Number of normals for this submesh.                                 |
| 0x10   | `int16`   | 2    | **rot_x**      | Local rotation in X (signed, scale 32767→180 degrees).              |
| 0x12   | `int16`   | 2    | **rot_y**      | Local rotation in Y.                                               |
| 0x14   | `int16`   | 2    | **rot_z**      | Local rotation in Z.                                               |
| 0x16   | `int16`   | 2    | **unk017**     | Usually 0; might indicate bone type.                                |
| 0x18   | `int16`   | 2    | **pos_x**      | Local position offset in X.                                         |
| 0x1A   | `int16`   | 2    | **pos_y**      | Local position offset in Y.                                         |
| 0x1C   | `int16`   | 2    | **pos_z**      | Local position offset in Z.                                         |
| 0x1E   | `int16`   | 2    | **parent**     | Parent submesh index (-1 for none).                                 |

---

#### DC Vertex (DcSc2_Vertex_t)

Each vertex is **16 bytes**, sometimes storing extra data in the last 2 bytes. Typically, you read them in a block.

| Offset | Data Type | Size | Name       | Description                                                                                |
|--------|----------|------|------------|--------------------------------------------------------------------------------------------|
| 0x00   | `float`  | 4    | **x**      | X coordinate (scaled, e.g., `* 16000.0` in the script).                                    |
| 0x04   | `float`  | 4    | **y**      | Y coordinate.                                                                              |
| 0x08   | `float`  | 4    | **z**      | Z coordinate.                                                                              |
| 0x0C   | `uint16` | 2    | **index**  | Lower 16 bits; sometimes used to store vertex index or a "command" flag.                   |
| 0x0E   | `uint16` | 2    | **flags**  | Upper bits; can encode weighting factor or additional command bits.                        |

**Special Note**: In some models, the `index` can exceed 32768, indicating a special “set” command (i.e., `isCmdPresent`). Also, the combination of `index` and `flags` might be reinterpreted as a float for weighting.

---

#### DC Triangle (DcSc2_Triangle_t)

Used within triangle strips. Each is **8 bytes** containing indices into the vertex and normal arrays plus UV data.

| Offset | Data Type | Size | Name             | Description                                                      |
|--------|----------|------|------------------|------------------------------------------------------------------|
| 0x00   | `uint16` | 2    | **vertex_index** | Index into the vertex pool.                                     |
| 0x02   | `uint16` | 2    | **normal_index** | Index into the normal pool (often parallels vertex index usage). |
| 0x04   | `int16`  | 2    | **uVal**         | Packed bits for U or a partial float.                            |
| 0x06   | `int16`  | 2    | **vVal**         | Packed bits for V or a partial float.                            |

The script sometimes re-reads `uVal`/`vVal` as floats by shifting bits. This is how UV coordinates are deduced.

---

#### DC TriStrip (DcSc2_TriStrip_t)

A triangle strip definition, **4 bytes + (count * 8) bytes** for the associated triangles. Typically:

| Offset | Data Type | Size | Name             | Description                                                                             |
|--------|----------|------|------------------|-----------------------------------------------------------------------------------------|
| 0x00   | `uint8`  | 1    | **strip_length** | Possibly a material ID or length reference.                                             |
| 0x01   | `uint8`  | 1    | **unkByte**      | Unknown usage.                                                                          |
| 0x02   | `uint8`  | 1    | **uv_coordinate**| Flags for how UV data is organized.                                                    |
| 0x03   | `uint8`  | 1    | **count**        | Number of DcSc2_Triangle_t entries following.                                          |
| 0x04+  | [array]  | `count * 8` | **triangles** | An array of [DcSc2_Triangle_t](#dc-triangle-dcsc2_triangle_t) structures.              |

---

#### DC Bone Info (DcSc2_BoneInfo_t)

Occasionally found after triangle data. The structure can vary. Below is a generic interpretation:

| Offset | Data Type | Size | Name      | Description                                                                                  |
|--------|----------|------|-----------|----------------------------------------------------------------------------------------------|
| 0x00   | `uint16` | 2    | **type**  | Indicates the kind of bone data (0=string, 1/2/4=transform data?).                           |
| 0x02+  | dynamic  | N/A  | **data**  | Depending on `type`, can be a string, or a small block of rotation/position.                |

The file often ends with multiple BoneInfo entries (sometimes zero-terminated strings for bone names).

---

## Arcade File Structure

### Arcade High-Level Overview

The Arcade version of Soul Calibur 1 typically has more explicit GPU commands packed in the data. A `.BIN` for Arcade often has:

1. **Main Mesh Struct** (`fmtSC1Mesh`): Holds some basic header info (name, unknowns, pointer to Table3, etc.).
2. **Table1** (`fmtSC1Mesh_Table1`): Similar to a “strip table,” listing local bone transforms and references to vertex data.
3. **Table2** (Vertices, `fmtSC1Mesh_Vertex` array): Interleaved or chunked vertex positions and/or normal data.
4. **Table3** (`fmtSC1Mesh_Table3`): GPU polygon render commands, with references to vertex indices and UV coordinates.
5. **Table4** (`fmtSC1Mesh_Table4`): Usually bone names or indices.

#### Arcade Main Mesh (fmtSC1Mesh)

Offsets vary slightly based on the presence of additional data. A typical approach:

| Offset | Data Type  | Size | Name                | Description                                                            |
|--------|-----------|------|---------------------|------------------------------------------------------------------------|
| 0x00   | `uint8`   | 1    | **unk001**          | Unknown.                                                               |
| 0x01   | `uint8`   | 1    | **unk002**          | Unknown.                                                               |
| 0x02   | `uint8`   | 1    | **unk003**          | Unknown.                                                               |
| 0x03   | `uint8`   | 1    | **unk004**          | Unknown.                                                               |
| 0x04   | `char[18]`| 18   | **name**            | ASCII string (model name?), can contain partial text or junk.          |
| 0x16   | `uint8`   | 1    | **unk005**          | Unknown.                                                               |
| 0x17   | `uint8`   | 1    | **chr_index**       | Possibly character ID or sub ID.                                       |
| 0x18   | `uint32`  | 4    | **table3_addr**     | Offset to Table3 (polygon commands).                                   |
| 0x1C   | `uint16`  | 2    | **table1_count**    | Number of Table1 (bone transform) entries.                             |
| 0x1E   | `uint16`  | 2    | **unk007**          | Unknown. Possibly padding or sub-type.                                 |
| 0x20+  | (varies)  | ...  | **table1**          | [fmtSC1Mesh_Table1](#arcade-table1-fmtsc1mesh_table1) array.          |
| ...    | (varies)  | ...  | **table2**          | Vertex data, see [fmtSC1Mesh_Vertex](#arcade-vertex-fmtsc1mesh_vertex).|
| ...    | (varies)  | ...  | **table3**          | Polygon commands, see [fmtSC1Mesh_Table3](#arcade-polygonfmt-table3).  |
| ...    | (varies)  | ...  | **table4**          | Optional bone names, see [fmtSC1Mesh_Table4](#arcade-table4-fmtsc1mesh_table4). |

---

#### Arcade Table1 (fmtSC1Mesh_Table1)

Each entry is **32 bytes**. Similar to Dreamcast’s submesh, it defines local transform, parent, and references to vertex data.

| Offset | Data Type | Size | Name           | Description                                       |
|--------|----------|------|----------------|---------------------------------------------------|
| 0x00   | `uint8`  | 1    | **bone_id0**   | Primary bone ID.                                 |
| 0x01   | `uint8`  | 1    | **bone_id1**   | Secondary bone ID.                               |
| 0x02   | `uint16` | 2    | **unk011**     | Unknown flags.                                   |
| 0x04   | `uint32` | 4    | **vert_addr**  | Offset to vertex data (part of Table2).          |
| 0x08   | `uint32` | 4    | **bone_addr**  | Offset to bone data, may be 0.                   |
| 0x0C   | `uint16` | 2    | **vert_count** | Number of position entries.                      |
| 0x0E   | `uint16` | 2    | **norm_count** | Number of normal entries.                        |
| 0x10   | `int16`  | 2    | **rot_x**      | Local rotation X (scaled).                       |
| 0x12   | `int16`  | 2    | **rot_y**      | Local rotation Y.                                |
| 0x14   | `int16`  | 2    | **rot_z**      | Local rotation Z.                                |
| 0x16   | `int16`  | 2    | **unk017**     | Often 0 or small integer.                        |
| 0x18   | `int16`  | 2    | **pos_x**      | Local position X.                                |
| 0x1A   | `int16`  | 2    | **pos_y**      | Local position Y.                                |
| 0x1C   | `int16`  | 2    | **pos_z**      | Local position Z.                                |
| 0x1E   | `int16`  | 2    | **parent**     | Parent index (-1 if none).                       |

---

#### Arcade Vertex (fmtSC1Mesh_Vertex)

Each vertex is **8 bytes**. There may be command flags that mark the start of normals or “set” commands.

| Offset | Data Type | Size | Name       | Description                                                      |
|--------|----------|------|------------|------------------------------------------------------------------|
| 0x00   | `int16`  | 2    | **x**      | X coordinate (signed).                                          |
| 0x02   | `int16`  | 2    | **y**      | Y coordinate (signed).                                          |
| 0x04   | `int16`  | 2    | **z**      | Z coordinate (signed).                                          |
| 0x06   | `uint8`  | 1    | **index**  | Lower bits for vertex index or command usage.                    |
| 0x07   | `uint8`  | 1    | **flag**   | Upper bits for extended index, or “store normal” vs “store pos.” |

A combination of `index` and `flag` can produce up to a 10-bit index if the game uses “PSX-like” 10-bit packing.

---

#### Arcade Polygon/Face Data (fmtSC1Mesh_Table3)

Often 24 or 28 bytes each, describing GPU draw commands. Key fields:

| Offset | Data Type | Size | Name         | Description                                                                                     |
|--------|----------|------|--------------|-------------------------------------------------------------------------------------------------|
| 0x00   | `uint32` | 4    | **GP0_ID**   | GPU command bits. High bits can indicate triangle (3 vertices) vs quad (4 vertices).            |
| 0x04   | `uint32` | 4    | **vertex1**  | Packed vertex indices (often 10 bits per vertex).                                               |
| 0x08   | `uint32` | 4    | **resev0**   | Varies; could be color or spare GPU command.                                                    |
| 0x0C   | `uint32` | 4    | **resev1**   | Present only if entry size=28 bytes (characters). Sometimes an extra command or color.          |
| 0x10   | `uint32` | 4    | **resev2**   | Usually contains the UV of the first vertex (or partial).                                       |
| 0x14   | `uint32` | 4    | **resev3**   | UV of the second vertex.                                                                        |
| 0x18   | `uint32` | 4    | **resev4**   | UV of the third (and possibly fourth) vertex.                                                   |

To decode vertex indices, bits are extracted in sets of 10. UV coordinates sometimes appear as `(U8, V8)` pairs, or a partial float.

---

#### Arcade Table4 (fmtSC1Mesh_Table4)

Potentially 32 bytes per entry, often containing:

| Offset | Data Type  | Size | Name    | Description                 |
|--------|-----------|------|---------|-----------------------------|
| 0x00   | `uint16`  | 2    | **index**| Possibly a bone index.      |
| 0x02+  | `char[30]`| 30   | **name** | Null-terminated name string. |

This might store the bone or object names for debugging or re-linking with the transform data in Table1.

---

## How to Parse and Load Models

Below is a high-level outline for **any** tool you’d create to import Soul Calibur 1 Dreamcast/Arcade models into a 3D program:

1. **Open the file** in binary mode and read the **header** (for Dreamcast: `DcSc2_t`; for Arcade: the `fmtSC1Mesh` structure).
2. **Validate or check** any magic bytes (there isn’t always a simple signature, so you rely on offsets to make sense).
3. **Read Submesh/Bone Table (Table1)**:
   - For Dreamcast: an array of `DcSc2_SubMesh_t`.
   - For Arcade: an array of `fmtSC1Mesh_Table1`.
   - Each entry has local transform data and pointers (offsets) to vertex data.
4. **Locate and read vertex data** (Table2):
   - Jump to the offset(s) given by `vert_addr` in each submesh/entry.
   - Read `vert_count` * `DcSc2_Vertex_t` (Dreamcast) or `fmtSC1Mesh_Vertex` (Arcade).
   - Optionally read normal data if `norm_count` > 0.
5. **Locate and read face/polygon data** (Table3):
   - For Dreamcast: read `DcSc2_TriStrip_t` entries from the `triangle_strip_table_pointer`.
     - Each strip contains a set of `DcSc2_Triangle_t`.
   - For Arcade: parse each `fmtSC1Mesh_Table3` command to figure out triangle or quad faces, plus UVs.
6. **Combine geometry**:
   - Reconstruct final vertex positions, applying local bone transforms or ignoring them if you want raw data.
   - Convert the GPU or strip commands into a typical index list of triangles (or quads that can be triangulated).
   - Gather or compute UV coordinates.
7. **Create skeleton**:
   - Use the `pos_x`, `pos_y`, `pos_z`, `rot_x`, `rot_y`, `rot_z` from each submesh/entry to build local transforms.
   - Combine them via their `parent` index to build a hierarchy.
8. **Apply weighting** (if the format provides it):
   - Dreamcast often encodes weighting in the high bits of the vertex’s last two bytes.
   - Arcade sometimes lumps all vertices belonging to a Table1 entry into a single bone, or you can guess the distribution.
9. **Read bone info/names** (Dreamcast’s DcSc2_BoneInfo_t or Arcade’s Table4) if needed to label bones or objects.
10. **Construct your final 3D model**:
   - Create mesh geometry from the collected vertices and faces.
   - Optionally build or attach a skeleton in your 3D software’s data structures.
   - Assign weights if desired.

By following these steps, you can replicate what the Maxscripts do and adapt it to other 3D programs or custom exporters/importers.

---
