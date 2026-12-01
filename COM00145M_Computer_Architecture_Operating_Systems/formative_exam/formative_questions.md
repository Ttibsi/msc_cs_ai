1.
The Von Neumann architecture underpins many general-purpose computers, but modern workloads place increasing demands on processor and memory performance.

[Suggested word count: 450–550 words in total across parts (a)–(d)]

(a) Explain the stored-program principle and the roles of the processor, main memory and input/output in a Von Neumann computer. Assess one advantage of the architecture.

(b) Critically analyse the Von Neumann bottleneck and evaluate its implications for system performance. Distinguish the underlying limitation from techniques used to mitigate it.

(c) Choose one modern workload (for example, AI inference, high-performance computing or a real-time control system). Critically examine two challenges that a conventional Von Neumann design may face in this context.

(d) Critically evaluate two architectural approaches that could mitigate the limitations identified above (for example, cache hierarchies, modified Harvard designs or parallel processing). Justify their suitability and identify at least one relevant trade-off for each.

2.
A computer uses 32-bit byte addresses. For this exercise, map only the first 128 KB (128 × 1,024 = 131,072 bytes) of its address space, beginning at 0x00000000. The system has 32 KB ROM, 16 KB RAM, 16 KB Flash and 8 KB memory-mapped I/O. Each I/O register is 32 bits wide and must begin on a 4-byte-aligned address. Allocate the components consecutively in the order ROM, RAM, Flash, I/O, with unused space at the end. Present the memory regions from top to bottom in this order, with UNUSED always appearing last. Do not map the rest of the 32-bit address space.

[Suggested word count: 150–200 words in total across parts (c) and (d)]

(a) Construct a labelled memory map showing the inclusive hexadecimal start and end addresses, and capacity, of each of the four components and the unused portion of the specified 128 KB region.

Note: You do not need to draw a diagram or upload any images or files. You may present your answer directly in the Canvas Rich Content Editor using a clearly labelled numbered list, a structured table, or another appropriately organised text format.

(b) Calculate the total allocated capacity and the unused capacity, in KB and bytes. Verify that your address ranges cover the specified region without overlaps or gaps.

(c) Critically analyse the importance of 4-byte alignment for the 32-bit memory-mapped I/O registers. Evaluate a possible consequence of a misaligned access, recognising that behaviour depends on the processor and bus.

(d) Critically evaluate two design considerations when allocating ROM, RAM, Flash and I/O regions in an embedded system. Justify how these considerations affect hardware decoding, future expansion or system efficiency.

3.
A processor uses a 256 MB SRAM-based cache and 8 GB DRAM main memory. The cache hit rate is 92%. Every request first performs a 2-cycle cache lookup. On a hit, the request completes after those 2 cycles. On a miss, the initial lookup is followed sequentially by a 6-cycle DRAM read and a further 2-cycle cache fill. No operations overlap. For this question, a miss therefore includes the initial cache lookup.

[Suggested word count: 250–300 words in total across parts (c) and (d)]

(a) Calculate the cache-hit time, cache-miss time and average memory access time (AMAT), in clock cycles. Show the formula and working.

(b) Recalculate AMAT for a 96% cache hit rate, keeping all other times unchanged. Determine the percentage reduction in AMAT relative to the 92% case.

(c) Critically analyse how cache hit rate influences memory performance. Evaluate the practical significance of the improvement calculated in part (b), noting any limitations of this simplified model.

(d) Critically evaluate the benefits and limitations of increasing cache capacity. Justify whether a larger cache necessarily improves overall performance, considering workload behaviour, latency, cost, area and power.

4. 
A magnetic disk rotates at 5,400 revolutions per minute (RPM). A track contains 200 sectors, each storing 512 bytes of user data. Assume one read head and that all 200 sectors can be transferred continuously during one full revolution. Ignore seek time, waiting for the first sector, sector gaps and controller overhead for the calculations. Use 1 MB = 1,000,000 bytes and 1 MiB = 1,048,576 bytes.

[Suggested word count: 150–200 words for part (d)]

(a) Calculate the duration of one complete disk revolution in milliseconds.

(b) Determine the ideal transfer time for one sector and the average transfer time per byte, using appropriate units.

(c) Calculate the ideal sequential transfer rate in bytes/s, decimal MB/s and binary MiB/s. Verify the unit conversions.

(d) Critically evaluate three reasons why real-world disk performance may differ from the ideal sequential transfer rate. Distinguish rotational period, average rotational latency and sustained transfer rate, and assess the effect of the stated assumptions.

5.
A simplified single-core round-robin scheduler manages 80 tasks. Each active task receives 16 ms of useful CPU execution per round and incurs 4 ms of switching overhead per scheduled turn. All 80 tasks initially execute their full slice. In a second scenario, 40 tasks remain in the rotation but yield immediately: each of these 40 incurs only the 4 ms overhead, with no useful execution. Assume no other delays and one scheduled turn per task in each complete cycle.

[Suggested word count: 150–200 words for part (d)]

(a) Calculate the total cycle time when all 80 tasks are active and the percentage of elapsed cycle time spent on useful execution.

(b) Determine one active task's useful CPU share as a percentage of total elapsed time, and its repeat interval in seconds and frequency in Hz.

(c) Analyse the change when 40 tasks yield. Calculate the new cycle time, useful CPU share per active task, repeat frequency of each active task, and overall useful CPU utilisation.

(d) Critically evaluate the impact of yielding and switching overhead on responsiveness and useful CPU utilisation in this model. Propose and justify two improvements, considering relevant trade-offs. Distinguish a task's increased CPU share from overall useful utilisation.
