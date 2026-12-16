## 4. Inspect dynamic linkage with Bootlin toolchain

### 4.1 - Which NEEDED entry in hello records its dependency on your library?

By running `aarch64-linux-readelf -d hello` we can access the dynamic sections of the ELF file. The NEEDED entries are libmessage.so and libc.so.6. The one that represents the ELF dependency on the library i created is `libmessage.so`.


### 4.2 - Where is print_message undefined, and where is it defined?

Using `aarch64-linux-readelf -s hello | grep print_message` we can take a look at the symbols inside the ELF file. Here, we can notice that print_message is marked as UND (undefined). That means that the function is not defined inside the binary and that the linker will resolve it at runtime.


### 4.3 - Which library supplies the C output routine used by message.c?

Since message.c is compiled as PIC and then linked to a shared object (libmessage.so) I tried to check the symbols table of this object by running `aarch64-linux-readelf -s libmessage.so | grep print_message`. That didn't tell me nothing about the library that gave message.c the access to stdout, so i removed the grep command and i saw `0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)` in the output. This told me that the output routine is provided by glib-2.17.

### 4.4 - How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine? 

I got the answer to this question while doing a breakdown of the Makefile provided by the instructor, since i don't have much experience with Makefiles.
In the Makefile, when compiling the `hello` target, we pass to the linker (with -Wl) a specifier to the -rpath subcommand, which writes in a dynamic section of the ELF the path where the dynamic loader should search for the library at runtime. We specify this directory by quoting: '$$ORIGIN', so that we encapsulate in a makefile variable the value $ORIGIN, and use '' to avoid having the shell interpret that as an environment variable. Since $ORIGIN is a linker token that specifies the directory in which the executable is contained, the dynamic loader will search for libmessage.so inside the directory of hello, even if we copy the two files to another machine.

#### Build Commands:

`make clean && make`


#### Execution on target:

Although this is not the correct workflow, I use Secure Copy Protocol command (`scp`) to send the executable and the shared object to the target via ssh: `scp hello libmessage.so user@raspberrypi:/home/user/lecture1`
Then I connect to the Raspberry Pi via ssh `ssh raspberrypi`, cd into the lecture1/ directory and execute the ELF: `./hello`, which outputs "Hello from a shared library!"
