# malloc-lab: product requirements

| | |
|:--|:--|
| **status** | draft |
| **owner** | vivek dhamale ([@v7xek](https://github.com/v7xek)) |
| **updated** | 2026-12-02 |

## 1. summary

malloc-lab is a drop-in replacement for malloc, free, calloc and realloc. it starts as an implicit free list and evolves through explicit free lists, segregated size classes and thread-local caches, with a benchmark harness that compares throughput and fragmentation against glibc at every step. it can be loaded into real programs with ld_preload.

## 2. problem

every program depends on the allocator, yet it is treated as a black box. building one teaches alignment, fragmentation, metadata layout and the trade-off between speed and memory use better than any lecture.

## 3. goals

- run python, git and ls under ld_preload
- within 1.5x of glibc throughput on the benchmark suite

## 4. non-goals

- beating jemalloc
- windows support

## 5. users

- systems students
- developers curious about allocator internals

## 6. user stories

- as a learner, i want each allocator version tagged so that i can compare designs
- as a tester, i want to run real programs on it so that i know it is correct, not just fast on benchmarks

## 7. functional requirements

| id | requirement | priority |
|:--|:--|:--|
| FR-01 | malloc, free, calloc, realloc with correct semantics | P0 |
| FR-02 | alignment guarantees | P0 |
| FR-03 | segregated lists and coalescing | P1 |
| FR-04 | large allocations via mmap | P1 |
| FR-05 | thread caches | P2 |
| FR-06 | heap visualiser | P2 |

<sub>P0 = needed for the first usable version · P1 = next · P2 = later</sub>

## 8. non-functional requirements

| id | requirement |
|:--|:--|
| NFR-01 | passes a stress test with random alloc/free patterns |
| NFR-02 | clean under valgrind and address sanitizer when built in debug mode |

## 9. success metrics

- ops per second vs glibc
- peak memory and fragmentation ratio
- real programs that run correctly

## 10. milestones

| milestone | scope |
|:--|:--|
| m1, implicit list | first fit, splitting |
| m2, explicit list | coalescing, boundary tags |
| m3, size classes | segregated lists, mmap path |
| m4, threads | locks, thread caches |
| m5, report | benchmarks, visualiser |

## 11. risks

| risk | mitigation |
|:--|:--|
| corrupting the heap of a real program | debug mode with canaries and heap consistency checks |

## 12. open questions

- how many size classes before metadata overhead outweighs the gain?
