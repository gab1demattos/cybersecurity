## Environment Setup

- First we must configure our environment so we can replicate the exploit. To do so, we need to turn off the address space randomization, to facilitate the exact addresses.

```bash
$ sudo sysctl -w kernel.randomize_va_space=0
```

- Then, we must compile the `format` program into 32-bit and 64-bit binaries by executing the commands provided in the `Makefile`.

![Image 1](/assets/LOGBOOK6/image1.png)

- Finally, we run the commands `dcbuild` and `dcup` to build and start the containers. And, in a separate terminal we run `dockps` to o find out the ID of the container.

![Image 2](/assets/LOGBOOK6/image2.png)
![Image 3](/assets/LOGBOOK6/image3.png)

## Question 1

## Task 1 - Crashing the Program

- The first task was to send a small message `hello` to server `10.9.0.5` and observe it being printed out by the target container (in the third line counting from the bottom).

```bash
$  echo hello | nc 10.9.0.5 9090
```
![Image 4](/assets/LOGBOOK6/image4.png)

- Then we must create a `badfile` with a payload to exploit the vulnerability. We do that by compiling the `build_string.py` file provided.

![Image 5](/assets/LOGBOOK6/image5.png)

- We then send the payload to the server and conclude that it crashes when trying to print out user input in the `myprintf()` function, once that the statement for proper return was not printed.

![Image 6](/assets/LOGBOOK6/image6.png)

## Task 2 - Printing Out the Server Program’s Memory

## Task 3 - Modifying the Server Program’s Memory
