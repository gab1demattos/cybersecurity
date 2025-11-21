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

The goal of this task is to exploit a format string vulnerability to modify the value of a specific `target` variable in the server's memory. This demonstrates the ability to write to arbitrary memory locations using the `%n` format specifier.

From the initial server printout and Task 2 analysis, we gathered this information:

**Target Variable Address:** 0x080e5068

**Input Buffer Offset:** 64 (The buffer starts at the 64th argument position on the stack).

### Task 3A - Change the Value to a Different Value

We constructed a payload containing:

- The address of the `target` variable (`0x080e5068`) at the beginning of the input buffer.

- The format specifier `%64$n`.

**Logic:**

- The address at the start occupies 4 bytes.

- The `%64$n` specifier tells `printf` to write the number of characters printed so far into the address stored at the 64th stack position.

- Since only the 4-byte address has been processed, `printf` writes the integer `4` into the target address.

![Image 7](/assets/LOGBOOK6/image7.png)

We then build the string and send it to the server.

![Image 8](/assets/LOGBOOK6/image8.png)

The server output confirms the value change from `0x11223344` to `0x00000004`:

![Image 9](/assets/LOGBOOK6/image9.png)

### Task 3B: Change the Value to 0x5000

To write a specific value, we must control exactly how many characters printf outputs before triggering `%n`.

**Desired Value:** `0x5000` (Hex) = `20480` (Decimal).

**Existing Output:** `4` bytes (from the address placed at the start of the buffer).

**Padding Needed:** 20480 - 4 = 20476 characters.

**Payload Structure:**

- Target Address (4 bytes).

- Padding specifier `%20476x` (prints 20476 characters of "filler").

- Write specifier `%64$n` (writes the total count 20480 to the target).

![Image 10](/assets/LOGBOOK6/image10.png)

We then build the string and send it, which forms this output:

![Image 11](/assets/LOGBOOK6/image11.png)

The target variable was successfully changed to `0x00005000`.