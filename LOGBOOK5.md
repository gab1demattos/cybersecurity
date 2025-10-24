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

## Task 1 -  Getting Familiar with Shellcode

- We were given the program `call_shellcode.c`, with the binary code provided from the two assemby codes. When compiling, two binaries are created: `a32.out` and `a64.out`. They benhave in a similar way.

## Task 2 - Understanding the Vulnerable Program

- The given program, `stack.c`, reads up to 517 bytes from a file named badfile into a stack buffer and then copies that data into another buffer of size 100 using `strcpy()`. Because it performs no bounds checking and BUF_SIZE is smaller than 517, a long badfile can overflow the buffer on the stack and corrupt nearby stack data such as the saved return address.

- To compile the program we first need to turn off the StackGuard and the non-executable stack protections. We also need to change ownership to root and enable the Set-UID bit.

![Image 2](/assets/LOGBOOK5/image2.png)

- We must change the variable `L1` of the `Makefile` in `Labsetup/code` folder to the value 10+8*5 and then compile it by running the command `make stack-L1`.

![Image 3](/assets/LOGBOOK5/image3.png)
![Image 4](/assets/LOGBOOK5/image4.png)