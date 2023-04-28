Questions will appear here!

28/04: spent much time this week struggling to get it to run on Ubuntu 22.04, both on my local machine and in a Dockerfile. I'm very close though, so expect a PR with a working Dockerfile soon. I should report all three existing ones aren't functional though...
Well, the Ubuntu one builds nicely, but the `allocscc` command in the README complains about missing headers unless ran with `allocscc -I/usr/local/src/liballocs/include -I/usr/local/src/liballocs/contrib/libsystrap/contrib/librunt/include -I/usr/local/src/liballocs/contrib/liballocstool/include -o test test.c`. Also, `ELFTIN` must be set in the env else allocscc complains, and that one could fallback to a relative path of `../../contrib/elftin/` if the variable isn't in the env. 

I've also got a few random potentially useful (but dreadfully boring) notes regarding building like it breaking with more recent versions of OCaml and gcc/g++. More annoyingly, have to remove `stream_err` and `__addrmap_max_stack_size` from librunt.c to avoid a conflict with liballocs.c which prevents building otherwise, on Ubuntu 22.04 at least. `__attribute__((weak))` would probably work and be cleaner, not sure why it's needed in the first place though. Anyway. 

pycallocs code looks nice and hacking-prone since it doesn't seem to be mystical and lacking in comments, so that's great! Can build but not test it yet, since I can't build libcrunch at all and it uses very few features from it. What's this `heap_index.h` header libcrunch imports but that's nowhere to be found?

As for actual (basic so far) liballocs questions:
- why is there a need for allocscc? It's quite complex, there's a lot going on with it. AFAIK it exists to leverage CIL/cilly heavily, but I'm not sure you ever explain why that's the case. Instrumentation as described in Documentation/overview-toolchain.txt, I assume?
- how is this instrumentation done in practice, in detail? I assume that's how `libsystrap` comes into play.
- curious about fake-libunwind and why it's needed