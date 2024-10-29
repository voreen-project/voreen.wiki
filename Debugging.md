Where did my memory go? -> [Heaptrack](https://github.com/KDE/heaptrack)

What corrupts my memory? -> [Valgrind](http://www.valgrind.org/), [Clang Memory Sanitizer](https://clang.llvm.org/docs/MemorySanitizer.html), [Clang Address Sanitizer](https://clang.llvm.org/docs/AddressSanitizer.html), [GCC Address Sanitizer](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)

Are there race conditions*? -> [Clang Thread Sanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html)

Why is my program so slow? -> [Profiling](profiling)

*: Yes, there are _a lot_ in Voreen unfortunately. You can try to focus on your code or do the good thing of fixing the rest of Voreen.