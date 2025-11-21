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

This task's purpose was to get the server to print out some data from memory.

### Task 2.A - Stack Data

The goal was to find out how many `%x` format specifiers were needed to get the server program to print the first four bytes of our input.

- So we could identify our input, we started with the number `AAAA`, which corresponds to `41414141` in hexadecimal. Then we tested how many `%08x` we needed to add to the string so that it would show our chosen input.

- After some trial and error, we concluded that with 64 `%08x` we could print the first four bytes of our input.

![Image 7](/assets/LOGBOOK6/image7.png)

![Image 8](/assets/LOGBOOK6/image8.png)

- As we can see, the last part of the server output clearly shows `41414141`, the first part of our input string. Therefore, there are 63 stack addresses between the format srting and the buffer.

### Task 2.B - Heap Data

This time, the goal was to print a secret message, a string stored in the heap. It's address is given by the server printout (`0x080b4008`):

```bash
server-10.9.0.5 | The secret message's address:  0x080b4080
```

To acheive this, we altered the given `buil_string.py` file with the information we just obtained. The changes made were:

- The content array (`N`) was initialized at 4;
- To the variable `number` the adress `0x080b4080` of the secret message was atributed;
- The line refering to `content[4:8]` was commented out;
- The string `s` was changed to `"%.8x"*63 + "%s"`. `*63` because that was the value we obtained in the former task and `%s` so the server could show the hiden value of the message.

![Image 9](/assets/LOGBOOK6/image9.png)

- We then ran the following commands in order to use the badfile we created to reveal the secret message:

```bash
$  python3 biuld_string.py
$ cat badfile | nc 10.9.0.5 9090
```
![Image 10](/assets/LOGBOOK6/image10.png)

- As we can see, the last part of the server output printed the string `A secret message`, so we concluded that was the secret message stored in the given address.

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

![Image 11](/assets/LOGBOOK6/image11.png)

We then build the string and send it to the server.

![Image 12](/assets/LOGBOOK6/image12.png)

The server output confirms the value change from `0x11223344` to `0x00000004`:

![Image 13](/assets/LOGBOOK6/image13.png)

### Task 3B: Change the Value to 0x5000

To write a specific value, we must control exactly how many characters printf outputs before triggering `%n`.

**Desired Value:** `0x5000` (Hex) = `20480` (Decimal).

**Existing Output:** `4` bytes (from the address placed at the start of the buffer).

**Padding Needed:** 20480 - 4 = 20476 characters.

**Payload Structure:**

- Target Address (4 bytes).

- Padding specifier `%20476x` (prints 20476 characters of "filler").

- Write specifier `%64$n` (writes the total count 20480 to the target).

![Image 14](/assets/LOGBOOK6/image14.png)

We then build the string and send it, which forms this output:

![Image 15](/assets/LOGBOOK6/image15.png)

The target variable was successfully changed to `0x00005000`.

## Question 2

### Does the vulnerability require the string to be on the stack?

- No. The vulnerability occurs because the `printf` function trusts that for every `%` specifier in the format string, there is a corresponding argument on the **stack**.

- If the format string is on the **heap**, but the attacker controls its content, they can still insert `%x` into the string. `printf` will read it and will fetch the corresponding value from the stack. Therefore Stack Reading and Crash attacks are possible even if the string is on the Heap.

### Which attacks would fail if the string were on the heap?

- Exploitation becomes much more limited if the format string is on the Heap.

- Reading Heap Memory via Arbitrary Address and Modifying Memory would not work if the buffer were allocated on the heap instead of the stack.

- In those attacks, we inserted the target address at the beginning of the buffer and used a specifier to go to a specific position on the stack. Because it was on the stack, we could just count the offset until the pointer reached the buffer itself.

- If the buffer were on the heap, there wouldn't be a simple offset that makes `printf` jump from the stack to the heap to fetch that address as an argument, finding irrelevant data on the stack.