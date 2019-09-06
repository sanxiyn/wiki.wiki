This page summarizes the history of GCC targets since GCC 4.9.0 released in 2014.

GCC targets have subdirectory under `gcc/config`.

Starting from GCC 5, GCC adopted a new versioning scheme that sets the minor version of the first release from the branch to 1 instead of 0.

## Targets

| Version | Targets |
| --- | :--- |
| 4.9.0 | aarch64 alpha arc arm avr bfin c6x cr16 cris epiphany fr30 frv h8300 i386 ia64 iq2000 lm32 m32c m32r m68k mcore mep microblaze mips mmix mn10300 moxie msp430 nds32 nios2 pa pdp11 picochip rl78 rs6000 rx s390 score sh sparc spu stormy16 tilegx tilepro v850 vax vms xtensa |
| 5.1.0 | nvptx added ([r217295](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=217295)), visium added ([r219219](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=219219)), picochip removed, score removed |
| 6.1.0 | ft32 added ([r223261](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=223261)) |
| 7.1.0 | riscv added ([r245224](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=245224)), mep removed |
| 8.1.0 | powerpcspe added ([r248429](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=248429)) |
| 9.1.0 | csky added ([r263628](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=263628)), gcn added ([r268022](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=268022)), or1k added ([r265963](https://gcc.gnu.org/viewcvs/gcc?view=revision&revision=265963)) |