# Question 1

## Environment Preparation

- First we must configure our environment so we can replicate the exploit. To do so, we need to turn off the address space randomization, to facilitate the exact addresses.

```bash
$ sudo sysctl -w kernel.randomize_va_space=0
```

- Then, we configure `/bin/sh` simbolic link to point to the `/bin/zsh` shell instead of the `/bin/dash` shell, because the later has implemented a security countermeasure that prevents itself from being executed in a Set-UID process.

```bash
$  sudo ln -sf /bin/zsh /bin/sh
```

![Image 1](/assets/LOGBOOK5/image1.png)

## Task 1 - Getting Familiar with Shellcode

- We were given the program `call_shellcode.c`, with the binary code provided from the two assemby codes. When compiling, two binaries are created: `a32.out` and `a64.out`. They benhave in a similar way.

## Task 2 - Understanding the Vulnerable Program

- The given program, `stack.c`, reads up to 517 bytes from a file named badfile into a stack buffer and then copies that data into another buffer of size 100 using `strcpy()`. Because it performs no bounds checking and BUF_SIZE is smaller than 517, a long badfile can overflow the buffer on the stack and corrupt nearby stack data such as the saved return address.

- To compile the program we first need to turn off the StackGuard and the non-executable stack protections. We also need to change ownership to root and enable the Set-UID bit.

![Image 2](/assets/LOGBOOK5/image2.png)

- We must change the variable `L1` of the `Makefile` in `Labsetup/code` folder to the value 10+8\*5 and then compile it by running the command `make stack-L1`.

![Image 3](/assets/LOGBOOK5/image3.png)
![Image 4](/assets/LOGBOOK5/image4.png)

## Task 3 - Launching Attack on 32-bit Program

### Investigation

The first step was to determine the offset between the start of the `buffer` and the saved return address on the stack. For that, we used GDB to debug the `stack-L1-dbg` program:

- First we set a breakpoint at the vulnerable function, which, in our case was the `bof` function because it had the `strcpy` function call.

```bash

(gdb) b bof

```

![Image 6](/assets/LOGBOOK5/image6.png)

- Then we did `(gdb) run` and `(gdb) next` to continue the workflow of the program until we reached the `strcpy` function call.

- There, we obtained the buffer and the frame pointer addresses, that are only used to calculate the relative offset, because we are on a GDB session.

- To calculate the offset, we subtract the frame pointer and the buffer addresses: `0xffffcb48 - 0xffffcab4 = 148 bytes`.

![Image 7](/assets/LOGBOOK5/image7.png)

### Exploiting

To exploit the buffer overflow vulnerability, we need to prepare a payload, which is done via the provided python script. This script however, is incomplete and needs some value changes:

- First we insert the correct 32-bit shellcode from the provided shellcode program.

```python

shellcode = (
  "\x31\xc0\x50\x68\x2f\x2f\x73\x68\x68\x2f"
  "\x62\x69\x6e\x89\xe3\x50\x53\x89\xe1\x31"
  "\xd2\x31\xc0\xb0\x0b\xcd\x80"
).encode('latin-1')

```

- Then, we change the `start` value to something so we can have an ample NOP Sled, and therefore have some margin of error. We choose 400.

- The return address is calculated based on the `ebp` value we gathered plus some other value to jump into our NOP Sled, executing NOPs until it hits the shellcode.

- The offset is calculated based on the offset calculated before plus 4 bytes which equals to 152 bytes.

![Image 8](/assets/LOGBOOK5/image8.png)

- We then run the python script, which loads the `badfile` with 517 bytes and we execute the vulnerable Set-UID program.

![Image 9](/assets/LOGBOOK5/image9.png)

- We can confirm the success of the exploit, because the program return a `root` shell by the `#` character.

![Image 10](/assets/LOGBOOK5/image10.png)

## Question 2

After creating the `badfile` that makes the attack possible, we used GDB to inspect the stack region where the overflow occurred and to identify where the shellcode begins and where the overwritten return address is located.

- Address of the `buffer` (obtained with `p &buffer`): `0xffffcab4`
- Frame pointer / `ebp` (obtained with `p $ebp`): `0xffffcb48`
- `start` value (size of the NOP sled before the shellcode): `400` bytes
- Offset to the saved return address: `152` bytes

Address where the shellcode will start (buffer + start): `0xffffcab4 + 400`

Therefore, we expect the first byte of the shellcode to be at `0xffffcc44`.

Address where the saved return address was overwritten (buffer + offset): `0xffffcab4 + 152`, which means the saved return address resides at `0xffffcb4c` on the stack.
