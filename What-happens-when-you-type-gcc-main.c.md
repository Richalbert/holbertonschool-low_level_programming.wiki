![main.c](https://github.com/Richalbert/holbertonschool-low_level_programming/blob/main/hello_world/img/hello-world.png)

# The compilation can be cut into 4 parts: 
1. a phase of preprocessing that complete the code with all include,
2. a phase of generating of the assembly code,
3. a phase of creating the machine code.
4. a phase of linking that creating the executable code


### first phase : preprocessing

<code>
      gcc -E main.c 1> main.tmp
</code>

### second phase : generate assembly code

<code>
     gcc -S main.c -o main.asm
</code>

### third phase : create a machine code

<code>
     gcc -c main.c -o main.o
</code>

### fourth phase : link object file and create executable code

<code>
    gcc main.o -o a.out
</code>





