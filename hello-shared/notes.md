# C code cross compile  using the  Bootline toolchain 

 

1. Compiler AArch64 gcc.
2. Position independent object file created using make for shared library object ".so"  -->  through -fPIC option for message.c
3. outputfile.txt confirms the two file created by make as hello.exe for AArch64 target, and anotheer as shared lib object libmessage.so
4. Based on outputReadelf.txt shows the dependeny in NEEDED as libc.so and libmessage.so

- print_message symbol is undefined in hello and defined in libmessage.so , which tells the source of print_message is in libmessage.so

- the C output routine used in message.c comes from libc.so

- runtime dynamic loader will find the libmessage.so using $ORIGIN ( i.e looking into the directory of executable itself ) provided during linking stage of executable