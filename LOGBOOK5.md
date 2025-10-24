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