
## Discussions and open questions

This Wiki is made in order to discuss the way to integrate a Frama-C modulle into meson, and how to define the exported API (function signatures and logic) to meson users

Module conception model, question to solve:

Module integration:
   1. Do we consider the module as a test() derivative ? (i.e. triggered by ``meson test`` ?
   2. Do we support specific meson target (i.e. new ``meson proof`` target) ?
   3. Do we define the module API as generic targets, that can be a dependency of any others (like ``custom_target()``
      meaning that the user is free to describe dependencies in other targets such as ``test()`` but also other ones.

The third solution seems better as it is less intrusive into meson core, and leave the integration model into projects to project's developers.

Module import is a standard meson mechanism:
```
framac = import('framac')
```

## About potential module API and signatures

API signature definition. Required fields are prefixed by ``*``

Frama-C execution configuration API

bool set_

parsing signature:

```
void parse(
  *str: name,                                    # unique identifier
  *input: list(files|source_set|build_tgt)       # source to parse (list of sources, being a configured source set, files or files list
                                                 # supporting generated sources is clearly a requirements (through, for e.g. build_tgt)
  *entrypoint: str,                              # entrypoint from which the kernel start analysis
  timeout: int                                   # analysis timeout (default 300 ?)
  machdep: str                                   # str is not strict enough... default to x86_32 ?
  cpp_extra_flags: list(str),                    # extra CPP cflags if needed, should be, most of the time, useless
  depends: list(build_dep)                       # target dependencies if required (source generation, etc.)
)
```