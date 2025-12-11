# Setup Environment

We first need to setup our environment for this lab by running the web server needed. We can do that by running `dcup` in the Labsetup folder.

We also need to add this line to the `/etc/hosts` file to map the hostname `www.seedlab-hashlen.com` to the web server container (`10.9.0.80`).

```bash
10.9.0.80 www.seedlab-hashlen.com
```

This is the result:

![Image 1](/assets/LOGBOOK10/10_1.png)

About the web server:
- The server accepts two commands: `lstcmd` (which will list all files in the `LabHome` folder) and `download` (which will return the contents of the specified file from the `LabHome` directory).
- An example request to the server is: `http://www.seedlab-hashlen.com/?myname=JohnDoe&uid=1001&lstcmd=1
&mac=dc8788905dbcbceffcdd5578887717c12691b3cf1dac6b2f2bcfabc14a6a7f11`

# Task 1

First we need to fill the `myname` variable, so for example, let's put it at `PedroMonteiro`, one of our group member's name.

Then, we need to go to the `key.txt` file in the `LabHome` directory and choose a par of `uid` and `key` values. We will use `uid=1001` and `key=123456`.

To finish, we need to calculate the `MAC`, which can be done by concatenating some of the other values, so it stays like this:

```bash
123456:myname=PedroMonteiro&uid=1001&lstcmd=1
```

After concatenating, we will get the sha256 of that string by running this command:

```bash
echo -n "123456:myname=PedroMonteiro&uid=1001&lstcmd=1" | sha256sum
```

![Image 2](/assets/LOGBOOK10/10_2.png)

The final URL is:

```
http://www.seedlab-hashlen.com/?myname=PedroMonteiro&uid=1001&lstcmd=1&mac=bcb52bb942cd8c3cd1db7b48842e5b9830ea0b8a63315ba5bbdcfcf2b9da2a9b
```

When we put it in the browser, the following message appears:

![Image 3](/assets/LOGBOOK10/10_3.png)

If we want the download the secret, we will have to run the same command to get other `MAC`, but with the download command, so:

```bash
echo -n "123456:myname=PedroMonteiro&uid=1001&lstcmd=1&download=secret.txt" | sha256sum
```

![Image 4](/assets/LOGBOOK10/10_4.png)

When we put it in the browser, we get the content of the `secret.txt` file:

![Image 5](/assets/LOGBOOK10/10_5.png)

# Task 2

We need to construct the padding of the following message, with the variables `uid=1001`, `myname=PedroMonteiro` and `key=123456`:

```
123456:myname=PedroMonteiro&uid=1001&lstcmd=1
```

Because the block size of SHA-256 is 64 bytes, the message will be paded to the multiple of 64 bytes which means for a length of 45 bytes, we do `64 - 45 = 19 bytes`, including `8 bytes` of the length field. The length of the message in term of bits is `45 * 8 = 360`, which is `0x168`

So the fully constructed padding will be:

```
"\x80"
"\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00"
"\x00\x00\x00\x00\x00\x00\x01\x68"
```

For the URL to work it needs to be written like this:

```
"%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%68"
```

# Task 3

We modifyed the provided C program `length_ext.c` to compute the MAC for the new message.

We replaced the placeholder values in the htole32 function calls within length_ext.c to match the 64-character hexadecimal MAC calculated in Task 1: `bcb52bb942cd8c3cd1db7b48842e5b9830ea0b8a63315ba5bbdcfcf2b9da2a9b`.

We changed the message to be appended to the desired command: `&download=secret.txt` and ensured the length was correctly updated to 20 bytes to reflect the length of the new command.

![Image 6](/assets/LOGBOOK10/10_6.png)

The modified program was then compiled  and executed

```bash
$ gcc length_ext.c -o length_ext -lcrypto
```

![Image 7](/assets/LOGBOOK10/10_7.png)

The execution of `./length_ext` outputted the New Forged MAC.

The final URL consists in combining the URL constructed in Task 1 with the padding calculated in Task 2 and the New Forged MAC.

The complete forged URL submitted to the server was:

```
http://www.seedlab-hashlen.com/?myname=PedroMonteiro&uid=1001&lstcmd=1%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%68&download=secret.txt&mac=0a837d71ba66a6bf7c3f326c0c95a5c98636600a868b930aaa17b62a230426dd
```

When sending the request to the server, the content of the `secret.txt` file was sucessfully displayed which confirmed the attack's success.

![Image 8](/assets/LOGBOOK10/10_8.png)
