# Region coding: map selection analysis

Working notes / raw material for [dme_region_coding.md](dme_region_coding.md).
Everything here was extracted from the binaries; wording is a first draft only.

## How the four slots are laid out

The selection routine at 1FF2 computes an offset and adds it to the map number in r2:

```
a = 2*T0 + 25h.6      ; conceptually
```

but with an early return when 25h.6 is clear:

```
X1ff2:
	clr	a
	mov	c,t0
	rlc	a		; a = T0
	mov	c,25h.6
	jnc	X1ffd		; 25h.6 clear -> return, r2 unchanged
	rlc	a		; a = 2*T0 + 1
	add	a,r2
	mov	r2,a
X1ffd:	ret
```

So each map has a four-entry block, and the offsets map onto the regions like this:

| Slot | Region | 25h.6 | T0 | Reachable via 1FF2 |
|---|---|---|---|---|
| +0 | USA/Canada/Australia/RoW-with-cat | 0 | 0 | yes |
| +1 | RoW (no cat/O2) | 1 | 0 | yes |
| +2 | California/Japan | 0 | 1 | **no** - the `jnc` returns first |
| +3 | Switzerland/Sweden | 1 | 1 | yes |

The arithmetic *would* produce +2 for the California/Japan combination (25h.6=0, T0=1).
The `jnc X1ffd` short-circuit is what makes that slot unreachable: when 25h.6 is clear
the routine returns before T0 is ever applied. So the +2 slot exists in the map tables
but no code path reaches it through 1FF2.

## Where region selection happens

1FF2 is called from eight sites. Three of them serve more than one map family, because r2
is set differently on different paths through the routine (and at 1DAC, 1FB1 and 1FCC r2
arrives via the 051D map-read auto-increment rather than a literal). That gives twelve
families in total:

| Base map (US) | Call site | Purpose |
|---|---|---|
| 4 | 1C3A | idle timing, temperature correction |
| 8 | 1C88 | idle timing, main map |
| 14 | 1C88 | WOT timing, main map |
| 18 | 1C55 | part throttle timing, temperature correction |
| 29 | 1FB1 | acceleration enrichment, low-rpm temperature (4Ch) |
| 34 | 1FCC | acceleration enrichment, all-rpm temperature (3Dh) |
| 43 | 1DAC | warmup enrichment |
| 49 | 1DD6 | idle fuel |
| 75 | 1DD6 | WOT fuel |
| 79 | 1DD6 | part throttle fuel |
| 87 | 1BAB | ISV maximum load |
| 91 | 1C88 | part throttle timing, main map |

The code around every one of these call sites is byte-identical in all four images
(28PINDME, 89DME, 88SDME, 944NA) - same sites, same `mov r2,#imm` values. The families
are therefore identical across variants; only the map data differs.

## The +2 (California/Japan) slot

This slot is the interesting one. In most families it is simply a second table entry
pointing back at the US map - same address, not a copy:

* **9 of 12** families: the +2 entry resolves to the *same address* as the US map.
* **3 of 12** families: it has its own definition - and those are exactly the three
  families where the cold-start selector at 1D10 (`r2 += 2`) is called.

1D10's only call sites are 1C3E, 1C59 and 1DB0, which correspond to base maps 4, 18 and 43.
So the +2 slot is dual-purpose:

| Base | +2 map | Role |
|---|---|---|
| 4 | 6 @1B04 | cold start, selected by 1D10 at 1C3E |
| 8 | 10 @13AC | unused California/Japan slot, points at the US map |
| 14 | 16 @1376 | unused California/Japan slot, points at the US map |
| 18 | 20 @1B0C | cold start, selected by 1D10 at 1C59 |
| 29 | 31 @15D3 | unused California/Japan slot, points at the US map |
| 34 | 36 @15B2 | unused California/Japan slot, points at the US map |
| 43 | 45 @1B14 | cold start, selected by 1D10 at 1DB0 |
| 49 | 51 @1538 | unused California/Japan slot, points at the US map |
| 75 | 77 @1544 | unused California/Japan slot, points at the US map |
| 79 | 81 @148C | unused California/Japan slot, points at the US map |
| 87 | 89 @164F | unused California/Japan slot, points at the US map |
| 91 | 93 @12CA | unused California/Japan slot, points at the US map |

That the unreachable slot was filled with pointers back to the US map is independent
evidence that California/Japan was *intended* to share the US fuel and timing maps,
rather than it being an accident of the short-circuit.

It also explains map 20: it is not a region map, it is the cold-start part-throttle
temperature correction occupying the otherwise-unused California/Japan slot.

## Do the variants actually differ?

"same data" means the parsed map - input variable, axis breakpoints and all values -
is identical to the US map despite living at a different address.

### 28PINDME

| US (+0) | RoW (+1) | California/Japan (+2) | Switzerland/Sweden (+3) |
|---|---|---|---|
| 4 @13BC | 5 @17D8 **differs** | 6 @1B04 same data | 7 @19F0 **differs** |
| 8 @13AC | 9 @17C8 **differs** | 10 @13AC points at US | 11 @19E0 **differs** |
| 14 @1376 | 15 @17A6 same data | 16 @1376 points at US | 17 @19BE same data |
| 18 @13C4 | 19 @17E0 **differs** | 20 @1B0C **differs** | 21 @19F8 **differs** |
| 29 @15D3 | 30 @18DA **differs** | 31 @15D3 points at US | 32 @1AF2 **differs** |
| 34 @15B2 | 35 @18D0 **differs** | 36 @15B2 points at US | 37 @1AE8 **differs** |
| 43 @1465 | 44 @17E8 **differs** | 45 @1B14 **differs** | 46 @1A00 **differs** |
| 49 @1538 | 50 @18A2 same data | 51 @1538 points at US | 52 @1ABA same data |
| 75 @1544 | 76 @18AE same data | 77 @1544 points at US | 78 @1AC6 same data |
| 79 @148C | 80 @17F6 **differs** | 81 @148C points at US | 82 @1A0E **differs** |
| 87 @164F | 88 @18E2 same data | 89 @164F points at US | 90 @1AFA same data |
| 91 @12CA | 92 @16FA **differs** | 93 @12CA points at US | 94 @1912 **differs** |

Genuinely different from US: RoW 8/12, Switzerland/Sweden 8/12.

### 89DME

| US (+0) | RoW (+1) | California/Japan (+2) | Switzerland/Sweden (+3) |
|---|---|---|---|
| 4 @13BC | 5 @17D8 **differs** | 6 @1B04 same data | 7 @19F0 **differs** |
| 8 @13AC | 9 @17C8 **differs** | 10 @13AC points at US | 11 @19E0 **differs** |
| 14 @1376 | 15 @17A6 same data | 16 @1376 points at US | 17 @19BE same data |
| 18 @13C4 | 19 @17E0 **differs** | 20 @1B0C **differs** | 21 @19F8 **differs** |
| 29 @15D3 | 30 @18DA **differs** | 31 @15D3 points at US | 32 @1AF2 **differs** |
| 34 @15B2 | 35 @18D0 **differs** | 36 @15B2 points at US | 37 @1AE8 **differs** |
| 43 @1465 | 44 @17E8 **differs** | 45 @1B14 **differs** | 46 @1A00 **differs** |
| 49 @1538 | 50 @18A2 same data | 51 @1538 points at US | 52 @1ABA same data |
| 75 @1544 | 76 @18AE same data | 77 @1544 points at US | 78 @1AC6 same data |
| 79 @148C | 80 @17F6 **differs** | 81 @148C points at US | 82 @1A0E **differs** |
| 87 @164F | 88 @18E2 same data | 89 @164F points at US | 90 @1AFA same data |
| 91 @12CA | 92 @16FA **differs** | 93 @12CA points at US | 94 @1912 **differs** |

Genuinely different from US: RoW 8/12, Switzerland/Sweden 8/12.

### 944NA

| US (+0) | RoW (+1) | California/Japan (+2) | Switzerland/Sweden (+3) |
|---|---|---|---|
| 4 @13BC | 5 @17BE same data | 6 @1AEA same data | 7 @19D6 same data |
| 8 @13AC | 9 @17AE **differs** | 10 @13AC points at US | 11 @19C6 same data |
| 14 @1376 | 15 @178C same data | 16 @1376 points at US | 17 @19A4 **differs** |
| 18 @13C4 | 19 @17C6 same data | 20 @1AF2 same data | 21 @19DE same data |
| 29 @15D3 | 30 @18C0 **differs** | 31 @15D3 points at US | 32 @1AD8 **differs** |
| 34 @15B2 | 35 @18B6 same data | 36 @15B2 points at US | 37 @1ACE same data |
| 43 @1465 | 44 @17CE **differs** | 45 @1AFA **differs** | 46 @19E6 same data |
| 49 @1538 | 50 @1888 **differs** | 51 @1538 points at US | 52 @1AA0 same data |
| 75 @1544 | 76 @1894 **differs** | 77 @1544 points at US | 78 @1AAC **differs** |
| 79 @148C | 80 @17DC **differs** | 81 @148C points at US | 82 @19F4 same data |
| 87 @164F | 88 @18C8 **differs** | 89 @164F points at US | 90 @1AE0 same data |
| 91 @12CA | 92 @16E0 **differs** | 93 @12CA points at US | 94 @18F8 **differs** |

Genuinely different from US: RoW 8/12, Switzerland/Sweden 4/12.

Notes on the above:

* Neither the +1 nor the +3 slot ever shares an address with the US map in any image -
  those two regions always get their own copy, even when the bytes are identical.
* 28PINDME and 89DME give identical results in every row, although the two files differ
  in 158 bytes elsewhere.
* On both turbo images the same four families are byte-identical copies for RoW and
  Switzerland/Sweden: 14 (WOT timing), 49 (idle fuel), 75 (WOT fuel), 87 (ISV max load).
* The NA image has no such clean pattern - its exceptions fall differently, and in several
  families RoW differs while Switzerland/Sweden is an identical copy of US.

## The lambda maps are selected separately (1D15)

The lambda correction-step maps do not go through 1FF2. They use their own selector:

```
X1d15:	mov	r2,#3eh		; map 62
	jb	25h.6,X1d1f	; RoW -> keep 62
	jnb	t0,X1d1f	; code plug open -> keep 62
	mov	r2,#41h		; 25h.6=0 AND T0=1 -> map 65
X1d1f:	ljmp	X0a65
```

This reaches map 65 exactly when 25h.6=0 and T0=1 - the California/Japan combination.
So this is the one place in the code where California/Japan is actually distinguishable
from the US setting. (It is byte-identical in all four images, and it is the reachable
replacement for the unreachable version at 0A5E, which tested only T0.)

It only matters when 25h.6 is clear, since RoW clears 20h.7 and skips lambda control
entirely - consistent with California/Japan being a cat/O2 region.

| US map | California/Japan | 28PINDME | 89DME | 944NA |
|---|---|---|---|---|
| 62 (step, condition unchanged) | 65 | @1659 points at US | @1659 points at US | @1659 points at US |
| 63 (step, changed to lean) | 66 | @1694 points at US | @1694 points at US | @1694 points at US |
| 64 (step, changed to not-lean) | 67 | @18EC **differs** | @18EC **differs** | @18D2 **differs** |

Maps 62/65 and 63/66 share an address outright, so two of the three correction steps are
literally the same map. Only 64 vs 67 has its own definition with different data - meaning
California/Japan differs from US in exactly one map in the whole image.

## Method

Call sites were found by scanning each binary for `ACALL 1FF2` (`F1 F2`, valid only within
the 1800-1FFF page) and `LCALL 1FF2` (`12 1F F2`), then cross-checked against the annotated
disassembly - eight sites, matching exactly.

One caveat worth recording: a raw byte scan also produces hits inside map data. An apparent
second selector routine at 0632 with eight callers turned out to be in a region the
disassembler emits as `db`/`dw` - data, not code - and was discarded. Anything found by
byte-pattern scanning in this ROM needs checking against the disassembly before it is trusted.

Addresses come from the two-stage table lookup (`find_map_location`); map contents come from
`parse_map`, both in `dme_maps.py`. Content comparison is on the parsed structure, so a map
counts as "same data" only if its input variable, breakpoints and values all match.
