# Deobfuscation report

## Input
Luraph *Superflow* build targeting **Luau / Roblox** (uses `buffer`, `bit32`, `task`).

| part | size |
|---|---|
| prelude (`_bsdata0` keys) | 855 chars |
| encrypted bytecode table | 10803 chars -> 3016 raw bytes |
| VM code | 719998 chars (incl. 490056-char encoded string blob) |

## VM structure found

* 4 interpreter loop variants (each is a register VM with its own opcode numbering and operand-array layout).
* Instructions are **encrypted in place and decrypted lazily** on first execution (xorshift stream keyed by a running state), and a jump op switches between variants at run time, so a one-shot static dump of the bytecode is not possible; the tool therefore extracts opcode semantics from the VM itself (see `02_vm_analysis/opcode_semantics.md`).
* Control flow is flattened ('superflow'): calls/returns are done through a trampoline (`y[90]=ret; K=9537; K=y[90]`).

## What the script does (recovered by execution)

```lua
local v1 = Vector2.new(0.85171191686461567, 0.49160358074674737, 0.95951880547226753)
local v2 = Instance.new("Folder")
local v3 = Instance.new("ScreenGui")
local v4 = Instance.new("Frame")
local v5 = Instance.new("Path2D")
v4.Parent = v3
v5.Parent = v4

```

Execution then **stalls** inside a flattened 32-bit-integer mixing routine (hash/PRNG-like, no Roblox calls). The last 400 VM instructions before the stall, with register values, are in `03_trace/stall_disassembly.txt`.

## Files

* `01_split/` – the file taken apart (prelude, bytecode table + raw bytes, VM code, string blob, pretty-printed VM)
* `02_vm_analysis/` – interpreter loops, **opcode semantics for every variant**
* `03_trace/recovered_trace.lua` – the script's Roblox API activity as pseudo-source
* `03_trace/stall_disassembly.txt` – disassembly of the loop the run got stuck in (if any)

## Run status (honest summary)

* Start-up of the script was recovered: it creates a `Folder`, a `ScreenGui`, a `Frame` and a `Path2D`
  (a Roblox vector-path object) and parents them, plus a colour/vector call with three floats.
  It also reads the globals `Color3, Rect, Vector2, UDim2, UDim, Vector3, Instance, CFrame, Random,
  identifyexecutor, Path2DControlPoint`, which suggests it goes on to draw a path with many control points.
* After that, the VM runs a long flattened integer routine over a **145,683-byte buffer** (random-looking
  bytes, so encrypted or compressed). A plain run of the whole script was left going for 17+ minutes
  in the mock and had **not finished**, so the part of the script *after* this routine was not observed
  and **the original source text could not be recovered**.
* The routine is probably finite, so a longer run (or a native Luau build instead of the WASM one used
  here, which is slow) may get further: `node js/run.mjs <script> trace.txt 100000 0`.
