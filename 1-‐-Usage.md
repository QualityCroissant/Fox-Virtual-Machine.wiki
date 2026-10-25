**Important:** as of v0.4-alpha, _FVM_ now supports graphics, via GLFW + OpenGL. However, due to GLFW being a dependency, you must have it installed to use _FVM_.
**But now:** If you are using the v0.9-beta deb package, you shouldn't have to worry about this!

FVM is split into two parts: the assembler, and the virtual machine. One does not need to use the assembler to write programs, though it is provided to abstract machine-code writing whilst there are no high-level languages that use FVM as a backend! The creation of such things would be very welcomed.

The virtual machine is called _fvmr_, for _Fox Virtual Machine Runtime_, whilst the assembler is called _fvma_, for _Fox Virtual Machine Assembler_. Currently, the runtime sources two files for usage: the _disk_ file, and the _rom_ file. These are located in the _hardware_ directory.

**If you are using the v0.9-beta deb package:** _rom_ and _disk_ are in /usr/bin/fvm/hardware (for now) and you also have access to the commands _fvmlr_ (load file into _rom_), _fvmld_ (load file into _disk_), and _fvmalr_ (assemble file then load into _rom_).

When running _fvma_, it expects an assembly file name to be provided via the CLI as the first argument to the program. This file should end in the extension _.fa_, for _Fox Assembly_. For example, running _fvma myProgram.fa_ will try to assembly the source file _myProgram.fa_. By default, _fvma_ writes the generated binary to a file called _a.fb_, the extension _.fb_ standing for _Fox Binary_. Any specified output file must end in this extension, as a safety feature to prevent an unintentional overwrite of the wrong file. The output file can be changed from its default of _a.fb_ by providing it as the second argument to the program, after the assembly source file. For example, _fvma myProgram.fa myBinary.fb_ will try to assemble the source _myProgram.fa_ into the binary _myBinary.fb_.

On the contrary, _fvmr_ currently does not accept any arguments to operate. This will be changed in the future. It will attempt to use the files in the _hardware_ directory (or, for now, in /usr/bin/fvm/hardware for the v0.9-beta deb package) to load _rom_ into _Main Memory_ and use _disk_ as the secondary storage area for the program during its runtime. So, at the moment, in order to run a _.fb_ program, its contents need to be written to _hardware/rom_ before it can be processed.

Here is an example of the full process of compiling and running a _.fa_ application, on a Linux system:

<code>$ ./fvma myProgram.fa myProgram.fb</code>

<code>$ cp myProgram.fb hardware/rom</code>

<code>$ ./fvmr</code>

Here is an example of doing the same thing with the v0.9-beta deb package version:

<code>$ fvmalr myProgram.fa myProgram.fb</code>

<code>$ fvmr</code>

Or:

<code>$ fvma myProgram.fa myProgram.fb</code>

<code>$ fvmlr myProgram.fb</code>

<code>$ fvmr</code>