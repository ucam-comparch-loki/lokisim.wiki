WARNING: The information on this page is prone to falling out of date rather quickly.

There are two main Loki simulators that we use: Lokisim and Veriloki. Veriloki is built from the same Verilog as will be used to fabricate the chip, so should (in theory) be perfectly accurate. Lokisim is much faster (500kHz vs 10kHz), but does not match Veriloki exactly (~5% out). The default parameters (e.g. off-chip memory latency) are chosen to match Veriloki as closely as possible.

# Lokisim
```
lokisim [simulator arguments] program [program arguments]
```

## Arguments
| Argument | Description |
| --- | --- |
| `-v[v[v]]` | Verbose mode. Print information about simulation state during execution. ([More detail](#-v).) |
| `--parameter=value` | Set the named parameter to the given value. ([Full list of parameters](#parameters).) |
| `--list-parameters` | List the available architecture configuration options. |
| `-Wwarning=value` | Switch on/off a named warning type. ([Full list of warnings](#warnings).) |
| `-callgrind <file>` | Dump output in the Callgrind format to a file. ([More detail](#-callgrind).) |
| `-energytrace <file>` | Dump counts of all significant energy-consuming events to a file. ([More detail](#-energytrace).) |
| `-instaddrtrace` | Print the address of each instruction executed to stdout. |
| `-insttrace` | Print the text form of each instruction executed to stdout. |
| `-ipkstats <file>` | Dump the number of times each instruction packet was executed. ([More detail](#-ipkstats).) |
| `-stalltrace <file>` | Dump information about each processor stall to a file. ([More detail](#-stalltrace).) |
| `-summary` | Print a summary of execution behaviour when execution finishes. ([More detail](#-summary).) |
| `-trace` | Print each instruction executed and its context to stdout. ([More detail](#-trace).) |

## Parameters
Note that other tools depend on certain values of some of these parameters (e.g. number of registers). The simulator is capable of modelling different configurations, but other tools will no longer be supported.

Parameters can be modified either in `config/parameters.txt`, or as command line parameters using the `--` prefix. Passing `--list-parameters` to the simulator will give an up-to-date list.

| Parameter | Default value | Description |
| --- | --- | --- |
| compute-tile-rows | 1 | Number of tiles with compute capabilities. There's a ring of non-compute tiles around the edge. |
| compute-tile-columns | 1 | Number of tiles with compute capabilities. There's a ring of non-compute tiles around the edge. |
| cores-per-tile | 8 | Number of cores in each tile. |
| memories-per-tile | 8 | Number of memory banks in each tile. |
| core-registers | 32 | Registers accessible through the instruction set. (Includes network buffers and fixed-function registers.) |
| core-scratchpad-size | 256 | Scratchpad size in words. |
| core-ipk-fifo-size | 8 | Instruction packet FIFO entries. Used for sending instructions between cores. |
| core-ipk-cache-size | 64 | Maximum number of instructions held in the L0 instruction cache. |
| core-ipk-cache-num-tags | 8 | Maximum number of instruction packets held in the L0 instruction cache. |
| core-channel-map-table-size | 15 | Number of output channels per core (excluding null channel). |
| directory-size | 16 | Entries in the [[ loki/architecture/memory/#directory | directory ]]. |
| memory-bank-size | 8192 | Size of each memory bank in bytes. |
| memory-bank-hit-under-miss | 1 | Can a memory bank serve another request while waiting on a miss? |
| memory-bank-latency | 3 | Total core-memory-core latency, including network. |
| main-memory-latency | 20 | Latency of main memory once it receives a request (i.e. excluding network latency) |
| main-memory-size | 256 * 1024 * 1024 | Size of main memory in bytes. |
| main-memory-bandwidth | 1 | Off-chip memory bandwidth in words per cycle. Limited by the number of memory controllers (simulator will warn about this).
| magic-memory | 0 | Flag which causes all memory accesses to complete instantaneously. |
| core-num-input-channels | 8 | Number of network inputs per core (both instruction and data). |
| core-input-fifo-size | 4 | Entries in each input network buffer of each core. |
| core-output-fifo-size | 4 | Entries in each output network buffer of each core. |
| memory-bank-input-fifo-size | 4 | Entries in each input network buffer of each memory bank. |
| memory-bank-output-fifo-size | 4 | Entries in each output network buffer of each memory bank. |
| router-fifo-size | 4 | Entries in each network buffer of each router. |

## Trace formats
### -callgrind
Dump the number of cycles and the number of instructions spent in each function. Uses the standard [Callgrind format](http://valgrind.org/docs/manual/cl-format.html), so can be read using standard tools such as [KCacheGrind](http://kcachegrind.sourceforge.net/html/Home.html).

### -energytrace
Dump numbers of events to a file in XML format. Events are clustered by component and then by type of event. For example:

```
<registers rdports="2" wrports="1" entries="32" width="32">
        <instances>8</instances>     // 8 register files were simulated
        <active>3019</active>        // A total of 3019 cycles spent doing work
        <w_op>1541</w_op>            // Write operations
        <w_oc>12793</w_oc>           // Total number of 1 bits written
        <w_hd>8057</w_hd>            // Total Hamming distance between words written
        <rd1_op>2058</rd1_op>        // Reads on port 1
        <rd1_oc>19859</rd1_oc>       // Total number of 1 bits read on port 1
        <rd1_hd>17834</rd1_hd>       // Total Hamming distance between words read on port 1
        <by1>314</by1>               // Times a read on port 1 was bypassed by a write to the same register
        <rd2_op>505</rd2_op>         // Reads on port 2
        <rd2_oc>6672</rd2_oc>        // Total number of 1 bits read on port 2
        <rd2_hd>3498</rd2_hd>        // Total Hamming distance between words read on port 2
        <by2>128</by2>               // Times a read on port 2 was bypassed by a write to the same register
</registers>
```

### -ipkstats
Dump a list of instruction packet addresses and the number of times that packet was executed to a file.

```
00005da0        1
00005de8        1
00005e40        6
00005f74        1
000060d8        1
000060e0        2
000060f0        1
```

### -v
A single message is emitted on stdout whenever an event of interest occurs. Adding more `v`s increases the amount of information shown.

* Log level 1:
    * Instructions executed
    * Memory access
* Log level 2:
    * All of the above
    * Flow of instructions through pipeline
    * Miss handling logic, routing decisions, etc.
* Log level 3:
    * All of the above
    * Main memory initialisation
    * Data passing through network buffers

### -stalltrace
A record of every time a processor stalls, the duration stalled (in cycles), and an estimated reason.
```
       cycle        core      reason    duration (instruction causing stall)
         298           0 memory data           3 (0x11d4: or r14, r2, r0)
         314           0       insts          14 (0x11e0: addu r15, r26, r0)
         399           0      output          15 (0x1590: stw r30, 40(r9) -> 1)
         477           0  forwarding           1 (0x5f74: fetch r10 -> 0)
         532           0 memory data          25 (0x15ec: or r11, r2, r0)
```

### -summary
Summary statistics of execution:
* All network channel configuration
    * Tuples represent (tile X, tile Y, core, output channel)
```
SETCHMAP: (1,1,0,0) -> banks 0-7 (insts)
SETCHMAP: (1,1,0,1) -> banks 0-7 (data)
```
* Table of time each core spent active/idle/stalled, and the reasons for being stalled
    * Tuples represent (tile X, tile Y, core)
* Some information on the type of instruction executed by each core (used to judge effectiveness of compiler optimisations)
* Memory access statistics for L0, L1 and main memory
    * Total accesses
    * Hits/misses
    * Bandwidth used
* Average IPC

### -trace
Prints each instruction executed and its context to stdout.

```
CPU0 0x0000d15c: ldw 0 9 0 28 0 1 p=0, regs={0,53548,0,0,0,0,0,0,267386800,267386800,53548,0,1,2,0,87480,88664,1048,87608,0,6402,6658,0,0,1456,0,53184,85232,0,0,0,0}
```
* `CPU0` = core on which instruction was executed
* `0x0000d15c` = memory address of instruction
* `ldw 0 9 0 28 0 1` = instruction, destination register, source register 1, source register 2, immediate 1, immediate 2, output channel
* `p=0` = contents of predicate register
* `regs={...}` = contents of register file

Basic memory activity is also displayed:
```
MEM3 0x0000d160 IPK_READ miss
```
* `MEM3` = bank on which operation took place
* `0x0000d160` = address requested by operation

## Warnings
Warnings can be toggled on or off using `-Wwarning=value`, where `value` is `0` or `1`.

| Warning | Description |
| --- | --- |
| all | All of the following.
| incoherence | Detect when one tile overwrites a cache line using potentially stale data. |
| read-only | Detect when attempting to modify a read-only memory location. |
| unaligned-memory | Detect when memory addresses are unaligned. Word accesses must be 4-byte aligned and half-word accesses must be 2-byte aligned. |
