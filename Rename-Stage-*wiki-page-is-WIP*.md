The rename stage is probably the most complicated stage created, and is like half the area too. It is based off of the MIPs R10k renaming scheme, although because of how I did checkpointing on branches it may be fairly different.

The main purpose is to rename registers, so while the program thinks there are 32 architectural registers, there are really 64-1024 physical registers. I won't go into deta

There are several components within this stage: 
*I cover all of this in much more depth below.
-Active list (AL): used for keeping track of the order of instructions. Each instruction is renamed in order and is retired (completed) in order in the active list.
-Register mapping table (RMT): Used for keeping track of what physical registers map to architectural registers. 
-Checkpointer module: On a branch, a bunch of data is stored by the checkpointer, which can later be access to undo instructions.
-Busy bit table (BBT): Tracks what physical registers have been allocated but not completed.
-Free list (FL): Tracks what physical registers are not in use.

Example of how this works:

1. Read the RMT for rs1,  rs2, and rd if applicable. rs1 and rs2 mappings will be used to know what physical registers to read, while the rd mapping will be used for later.

2. If rd is used, read the top of the free list to get a unused physical register. This will be used as the destination for rd (and will be referred to as new phys rd). Note that in the case below 10, 54, and 64 would all be allocated, while the rest and unused physical registers.
18
20 <-- back
10
54
64
35 <-- front
30

3. If the active list is not full, a new entry is allocated. This entry consists of the old physical register of the destination register of the instruction along with a bit to signify if it even needs a destination register. In the case below, instruction 0x10 is allocated, incrementing the front pointer.
1, 54 (pc = 0x04) <-- back
0, 64 (pc = 0x08) 
1, 64 (pc = 0x0C) <-- old front
1, 25 (pc = 0x10) <-- new front, on posedge clk

4. Update the RMT so that the rd register maps to the physical register gotten from the free list
RMT[rd] = 35 (not 25)

5. In the busy bit table, mark the new phys rd register as in use.

6. If any of these lists are empty (free list) or full (active list), stall

7. If the instruction is a branch, save the RMT, bbt, active list front, and free list front in the checkpoint module.

8. Send the instruction out.

9. When the instruction is complete AND it is the last instruction in the active list, 


