# SC-55 mkI Extra Sounds Patch

This patch adds **33 GS variation sounds** to the Roland SC-55 mkI v1.21 and v2.00 sound maps.

The two firmware versions have the same available melodic sound set, but their firmware and internal data are not identical. A separate patch is therefore provided for each version. **Use only the patch that matches the original firmware version of your unit.**

Existing sounds, map entries, drum maps, and executable code are retained.

## Contents

| File | Description |
| --- | --- |
| `patches/sc-55_v1.21.bdf` | BSDIFF patch for an original SC-55 v1.21 control ROM. Produces the modified v1.22 ROM. |
| `patches/sc-55_v2.00.bdf` | BSDIFF patch for an original SC-55 v2.00 control ROM. Produces the modified v2.01 ROM. |
| `SC55_Extra_Sounds_AB_Demo.mid` | A 2:46 demonstration of all 33 additions. Each original bank-0 capital tone is followed by its new variation using the same C–E–G–C phrase. |
| `SC55_Extra_Sounds_AB_Demo_Cue_Sheet.txt` | Timed index for the A/B MIDI demonstration. |

The repository contains patches only. Original and modified ROM images are not distributed.

## Applying a patch

You will need:

- A legally obtained dump of the original control ROM from your own SC-55
- The matching `.bdf` patch from this repository
- A BSDIFF-compatible patching tool such as `bspatch`

### SC-55 v1.21

```sh
bspatch SC-55_v1.21.bin SC-55_v1.22.bin patches/sc-55_v1.21.bdf
```

### SC-55 v2.00

```sh
bspatch SC-55_v2.00.bin SC-55_v2.01.bin patches/sc-55_v2.00.bdf
```

> [!CAUTION]
> Do not apply a patch to the wrong firmware version. Before programming or installing the result, confirm that its SHA-256 checksum matches the expected value below. Keep an untouched backup of your original ROM.

## Checksums

### Patch files

| File | SHA-256 |
| --- | --- |
| `sc-55_v1.21.bdf` | `72cf3d9e2fcfbbbe34fc995d21055042b6305a1f2455ed34668033deca24efb6` |
| `sc-55_v2.00.bdf` | `fea5892d061a52b500653d47f807c9ad38ae5adfc246fd6fe745f00b4a0e82ba` |

### Expected patched output

| Output | Size | SHA-256 |
| --- | ---: | --- |
| `SC-55_v1.22.bin` | 262,144 bytes | `bf4a1cd0e2ea382e848c09841eab7c1350ef1a128e8524084f42a7ea3f8a7c54` |
| `SC-55_v2.01.bin` | 262,144 bytes | `f740638fbb1c5af639523b5e5547cf7e03fd22d252027fa6ac800a5ebbe3e7f0` |

## Added sounds

The bank number below is the **Bank Select MSB**. Program numbers are shown as 1–128.

| Bank | Program | Sound |
| ---: | ---: | --- |
| 1 | 39 | SynthBass101 |
| 1 | 58 | Trombone 2 |
| 1 | 61 | Fr.Horn 2 |
| 1 | 81 | Square |
| 1 | 82 | Saw |
| 1 | 99 | Syn Mallet |
| 1 | 103 | Echo Bell |
| 1 | 105 | Sitar 2 |
| 2 | 103 | Echo Pan |
| 3 | 124 | Bird 2 |
| 8 | 1 | Piano 1w |
| 8 | 2 | Piano 2w |
| 8 | 3 | Piano 3w |
| 8 | 4 | Honky-tonk w |
| 8 | 12 | Vib.w |
| 8 | 13 | Marimba w |
| 8 | 41 | Slow Violin |
| 8 | 82 | Doctor Solo |
| 9 | 15 | Carillon |
| 9 | 119 | Elec Perc 1 |
| 16 | 1 | Piano 1d |
| 16 | 5 | E.Piano 1v |
| 16 | 6 | E.Piano 2v |
| 16 | 7 | Harpsi.w |
| 16 | 17 | 60's Organ1 |
| 16 | 20 | Church Org.3 |
| 16 | 25 | Nylon Gt.o |
| 16 | 29 | Funk Gt.2 |
| 16 | 40 | Rubber Bass |
| 16 | 63 | AnalogBrass1 |
| 16 | 64 | AnalogBrass2 |
| 24 | 5 | 60's E.Piano |
| 24 | 7 | Harpsi.o |

## Sound-source background

The added definitions were taken from the SCC-1 v1.30 control ROM, where this expanded group first appeared. The SCC-1 was selected because its Roland sound architecture and control data are sufficiently close to the original SC-55 to provide a practical, verifiable source. The SC-55mkII subsequently used the same expanded logical sound map.

Although these instruments use closely related Roland PCM-synthesis hardware, their PCM ROM sets and sample layouts are not identical. An SC-55 mkI will therefore not necessarily sound identical to an SCC-1 or SC-55mkII when playing the added selections.

## Technical notes

The SCC-1 and SC-55 mkI use closely related sound-generation hardware, but they do not contain identical PCM ROM images. Their three PCM ROMs have different Roland part numbers and different contents. The sample-directory record format is the same: bytes 1–3 contain a 24-bit PCM start address, while the remaining fields describe playback boundaries, looping, and tuning.

A comparison of 878 corresponding SCC-1 and SC-55 sample records found identical bytes 4–15 in every pair, but 704 pairs use different PCM start addresses. All of those address differences are aligned to the 32-sample FCE-DPCM compression block size. The addresses therefore reflect different placement or selection of sample material in the two PCM ROM sets; they are not interchangeable encodings of an identical ROM layout. Copying SCC-1 records verbatim consequently selects unrelated data and produces noisy playback on an SC-55.

This patch imports the SCC-1 tone programming and map entries, then adapts them to the SC-55 PCM set. Native SC-55 sample-directory records are reused where suitable counterparts exist. The eight additional electric-piano slices have no exact decoded match anywhere in the SC-55 PCM ROMs, so existing SC-55 substitutes are used instead. Those substitutions were selected systematically from compatible neighbouring records and verified in playback. They are useful musical approximations, not verbatim copies of the samples found in the SCC-1 wave ROMs.
