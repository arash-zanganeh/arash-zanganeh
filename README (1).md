# Arash Zanganeh

I’m an M.Sc. student in Computer Engineering at the **University of Tehran**, specializing in computer architecture and systems.

I study how data layout and access order affect memory performance. I use Python to model caches and C to measure how long memory accesses take on a processor. I’m also interested in system-level modeling, hardware–software co-design, and hardware assurance.

[ORCID](https://orcid.org/0009-0002-7171-7319) · [Google Scholar](https://scholar.google.com/citations?user=uW_ba-wAAAAJ)

## [Setwalk](https://github.com/arash-zanganeh/setwalk) · Interactive cache simulator

**Can adding 64 bytes of padding turn every access into a cache miss?**

[Run the demo](https://arash-zanganeh.github.io/setwalk/) · [Explore the lab in Persian or English](https://arash-zanganeh.github.io/setwalk/lab.html)

I maintain Setwalk, a browser-based lab for exploring cache conflicts. In this example, the simulator reads the first byte of each of nine rows in order for 128 passes. The eight-way LRU cache starts empty, with 64 sets and 64-byte lines.

| Row stride | Sets used | Simulated misses |
| ---: | ---: | ---: |
| 4,032 B | 9 | 9 |
| **4,096 B** | **1** | **1,152** |
| 4,160 B | 9 | 9 |

At 4,096 bytes, nine lines compete for eight slots in one set. Each line is evicted just before its next use. Add another 64 bytes and the rows land in nine different sets.

### A question for replication

In a separate [timing experiment](https://github.com/arash-zanganeh/setwalk#timing-experiment--separate-observable) on one machine, the three strides had similar timings at nine rows. At thirteen rows, median time per load was 6.21 ns for the 4,096-byte stride and 1.83 ns for 4,160 bytes. Does that gap appear on your processor?

I’d welcome [benchmark results](https://github.com/arash-zanganeh/setwalk/issues) with your CPU model, compiler flags, and raw timings.
