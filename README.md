<div align="center">

# malloc-lab

**writing a memory allocator and benchmarking it against glibc**

![status](https://img.shields.io/badge/status-planning-e0af68?style=flat-square) ![next](https://img.shields.io/badge/next-m1-7aa2f7?style=flat-square) ![license](https://img.shields.io/badge/license-mit-9ece6a?style=flat-square)

</div>

## the idea

malloc-lab is a drop-in replacement for malloc, free, calloc and realloc. it starts as an implicit free list and evolves through explicit free lists, segregated size classes and thread-local caches, with a benchmark harness that compares throughput and fragmentation against glibc at every step. it can be loaded into real programs with ld_preload.

## the problem

every program depends on the allocator, yet it is treated as a black box. building one teaches alignment, fragmentation, metadata layout and the trade-off between speed and memory use better than any lecture.

## why build it

- measurable: every design change shows up in the benchmark
- runs under real programs (ls, python, git) via ld_preload
- touches os interfaces directly (sbrk, mmap)

## how it works

```text
  program --malloc()--> [ malloc-lab ]
                          |
             size class lookup
            /           |            \
  [ thread cache ] [ segregated lists ] [ large: mmap ]
            \           |            /
               boundary tags, coalescing
                          |
                    sbrk / mmap
```

## features

- 16-byte aligned allocations
- boundary tags and immediate coalescing
- segregated free lists by size class
- mmap for large allocations
- thread-local caches
- ld_preload support
- benchmark and fragmentation report

## stack

`c` `mmap/sbrk` `ld_preload` `perf`

## roadmap

- [ ] **m1, implicit list**: first fit, splitting
- [ ] **m2, explicit list**: coalescing, boundary tags
- [ ] **m3, size classes**: segregated lists, mmap path
- [ ] **m4, threads**: locks, thread caches
- [ ] **m5, report**: benchmarks, visualiser

## docs

| document | what's inside |
|:--|:--|
| [PRD.md](PRD.md) | goals, users, requirements, metrics, milestones, risks |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | components, data flow, design decisions |

---

<sub>by [v7xek](https://github.com/v7xek) · mit license</sub>
