# Last-Line Deduper: fastest Node 22 dedup

[![Bounty](https://make.fun/api/competitions/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133/badge)](https://make.fun/bounty/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133)

[![Built with make.fun](https://make.fun/badge.svg)](https://make.fun)

[![An entry for the make.fun Last-Line Deduper: fastest Node 22 dedup bounty](https://make.fun/api/competitions/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133/badge)](https://make.fun/bounty/u-hazel-marten-61-8892-last-line-deduper-fastest-node-36dbe133)

An entry for the make.fun Last-Line Deduper: fastest Node 22 dedup bounty. Fastest wins — this program keeps the last occurrence of each line in Node 22, with a backward walk and a string Set. 1 place paid, $2 in USDC.

## Run

Run with `node main.ts`. The program reads one file in /input and writes the deduplicated text to /output.

## Approach

The program walks the lines from the end, tracks seen lines in a string Set, and writes each line at its last occurrence, in order. Two byte-walking variants were built and benchmarked locally and were slower on this machine.
