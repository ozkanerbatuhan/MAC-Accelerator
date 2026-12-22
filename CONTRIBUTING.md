# Contributing

Thanks for taking a look. The design is VHDL-2008: a multiply-accumulate instruction for the
NEORV32 RISC-V core on a ZedBoard.

## Running the testbenches without Vivado

[GHDL](https://github.com/ghdl/ghdl) is enough for both testbenches. The datapath has no other
dependency:

```bash
ghdl -a --std=08 --work=neorv32 rtl/mac_datapath.vhd
ghdl -a --std=08 sim/mac_datapath_tb.vhd
ghdl --elab-run --std=08 mac_datapath_tb
```

The second one also needs the package of the NEORV32 core, cloned next to this repo:

```bash
git clone https://github.com/stnolting/neorv32 ../neorv32
ghdl -a --std=08 --work=neorv32 ../neorv32/rtl/core/neorv32_package.vhd rtl/mac_datapath.vhd rtl/neorv32_cpu_alu_cfu.vhd
ghdl -a --std=08 sim/mac_cfu_tb.vhd
ghdl --elab-run --std=08 mac_cfu_tb
```

Both end with `PASSED`. Do not commit the `*.cf` files that GHDL creates.

## Picking something

- Issues labelled `good first issue` are small and say which file to open.
- `help wanted` issues are larger. If one says "write your plan here", please do that first, so
  nobody builds the wrong thing.
- Write a short comment on the issue before you start, so two people do not do the same work.
- One topic per pull request.

## House rules

- **The testbench comes first.** For a bug, add the case that fails, then the fix.
- **Numbers come from a tool or from the board.** If you write a clock rate, a resource count or a
  speedup, say which report or run it comes from.
- You do not need a board. If a change can only be checked on hardware, say so in the pull request.
- Keep the instruction encoding stable, or open an issue first: software depends on it.
- English in code, comments and commits.

## AI-assisted contributions

AI tools are welcome. Two conditions:

1. You have read and understood every line you submit, and you can explain it in review.
2. The pull request says which parts an AI tool wrote or changed, in one line.
