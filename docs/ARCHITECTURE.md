# malloc-lab: architecture

## overview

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

## components

| component | responsibility |
|:--|:--|
| **frontend** | size class lookup |
| **caches** | per-thread free lists |
| **backend** | segregated lists, coalescing |
| **os layer** | sbrk and mmap |
| **bench** | workload traces and reports |

## data flow

1. request arrives
2. thread cache hit returns immediately
3. otherwise segregated list search
4. otherwise grow the heap
5. free pushes to cache or coalesces

## design decisions

### evolve in tagged versions

- **why:** the history itself teaches the trade-offs
- **considered:** single final design
