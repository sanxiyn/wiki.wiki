This page summarizes the history of LLVM targets since LLVM 3.5.0 released in 2014.

LLVM has two kinds of targets: default and experimental. All targets have subdirectory under `lib/Target`. Default targets are those listed in `LLVM_ALL_TARGETS` variable in toplevel `CMakeLists.txt` file. Experimental targets are those which aren't. Before LLVM 3.8.0 LLVM used autoconf build system instead of CMake, and default targets were listed in `ALL_TARGETS` variable in toplevel `configure` file.

Starting from LLVM 4.0, LLVM adopted a [new versioning scheme](http://blog.llvm.org/2016/12/llvms-new-versioning-scheme.html) that fixes the minor version to 0.

## Default targets

| Version | Default targets |
| --- | :--- |
| 3.5.0 | AArch64 ARM CppBackend Hexagon Mips MSP430 NVPTX PowerPC R600 Sparc SystemZ X86 XCore |
| 3.6.0 | No changes |
| 3.7.0 | BPF added ([r239425](http://llvm.org/viewvc/llvm-project?view=revision&revision=239425)), R600 renamed to AMDGPU ([r239657](http://llvm.org/viewvc/llvm-project?view=revision&revision=239657)) |
| 3.8.0 | No changes |
| 3.9.0 | CppBackend removed ([r268631](http://llvm.org/viewvc/llvm-project?view=revision&revision=268631)) |
| 4.0.0 | Lanai made default ([r279498](http://llvm.org/viewvc/llvm-project?view=revision&revision=279498)), RISCV added ([r285712](http://llvm.org/viewvc/llvm-project?view=revision&revision=285712)) |
| 5.0.0 | RISCV made experimental ([r310796](http://llvm.org/viewvc/llvm-project?view=revision&revision=310796)) |
| 6.0.0 | No changes |

## Experimental targets

| Version | Experimental targets |
| --- | :--- |
| 3.5.0 | No experimental targets |
| 3.6.0 | No changes |
| 3.7.0 | WebAssembly added ([r241022](http://llvm.org/viewvc/llvm-project?view=revision&revision=241022)) |
| 3.8.0 | AVR added ([r252865](http://llvm.org/viewvc/llvm-project?view=revision&revision=252865)) |
| 3.9.0 | Lanai added ([r264578](http://llvm.org/viewvc/llvm-project?view=revision&revision=264578)) |
| 4.0.0 | No changes |
| 5.0.0 | Nios2 added ([r304144](http://llvm.org/viewvc/llvm-project?view=revision&revision=304144)) |
| 6.0.0 | ARC added ([r311667](http://llvm.org/viewvc/llvm-project?view=revision&revision=311667)) |