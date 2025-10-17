# Question 1 

## Task 1 - Manipulating Environment Variables
 
```bash
# View all environmental variables
$ printenv  
$ env

# View specific variables
$ printenv PWD
$ env | grep PATH

# Create variable
$ export VAR=value  

# Remove variable
$ unsert VAR    

```

## Task 2 - Passing Environment Variables from Parent Process to Child Process

- Using fork() and a function that prints all variables in a process we compared the environment of parent and child processes
- First, we compiled and executed the code where the child process' variables are displayed

```bash
$ gcc myprintenv.c -o myprintenv
$ ./myprintenv > file1.txt
```
- Then modifyed code to print the parent's variables

```bash
$ gcc myprintenv.c -o myprintenv
$ ./myprintenv > file2.txt
```
- Used ``diff`` to check if both processes variables are the same

```bash
$ diff file1.txt file2.txt
```
- Concluded that child processes inherit all environment variables from parent

## Task 3 - Environment Variables and `execve()`

- When calling `execve()` to run `/usr/bin/env`, all environmental variables were displayed
- When `execve()` was called using NULL as the third parameter, no environmental variables were displayed, which means the new program did not receive variables
- We modified the program to pass the environ global variable as the  third parameter and all environmental variables were displayed
- In conclusion, the environmental variables must be explicitly passed to the new program when using `execve()`

## Task 4 - Environment Variables and `system()`

- Called `system(“/usr/bin/env”)` and all environmental variables were displayed 
- Concluded that `system()` automatically propagates all environment variables to the executed command through the intermediate shell process

## Task 5 - Environment Variable and Set-UID Programs

- Created a program that prints all environment variables and compiled it

```bash
$ gcc task5.c -o task5
```
- Made it a Set-UID program owned by root

```bash
$ sudo chown root task5
$ sudo chmod 4755 task5
```
- Set environment variables as normal user

```bash
$ export PATH=/custom/path:$PATH
$ export LD_LIBRARY_PATH=/custom/lib
$ export CUSTOM_VAR="test_var"
```
- Executed the Set-UID program and observed which variables were inherited

```bash
$ ./task5 | grep -E "PATH|LD_LIBRARY_PATH|CUSTOM_VAR"
```
- Regular variables like PATH and custom variables were inherited, but security-sensitive variables like LD_LIBRARY_PATH were filtered out
- Concluded that dangerous environment variables are automatically filtered in Set-UID programs for security protection

## Task 6 - The PATH Environment Variable and Set-UID Programs

- Confirm we are operating as a normal user without special privileges
```bash
$ whoami
seed
```

- Complie program that uses the relative path for the ls command in `system()` call, rather than the absolute path
```bash
$ gcc task6.c -o task6
```

- Change program's owner to root and make it Set-UID
```bash
$ sudo chown root task6
$ sudo chmod 4755 task6
```
![Task 6 setup](/assets/LOGBOOK4/6_setup.png)

- Link temporarily `/bin/sh` to `/bin/zsh` in order to avoid security protections that exist in dash shell
```bash
$ sudo ln -sf /bin/zsh /bin/sh
```
![Link shell](/assets/LOGBOOK4/6_link_shell.png)

- Create malicious code
![Malicious Code](/assets/LOGBOOK4/6_mal_code.png)

- Changing PATH variable to make system search in `/tmp` directory first when looking for commands
```bash
$ export PATH=/tmp:$PATH
```
![Path Var](/assets/LOGBOOK4/6_path_var.png)

- When running the program we can see that it runs with root privileges and finds our malicious `/tmp/ls` first than `/bin/ls` due to the manipulated PATH variable
![Attack](/assets/LOGBOOK4/6_attack.png)

- Linking back `/bin/sh` to `/bin/bash` in order to return the system to a secure state
```bash
$ sudo ln -sf /bin/dash /bin/sh
```
![Link Back](/assets/LOGBOOK4/6_link_back.png)

# Question 2 - Task 8 (Invoking External Programs Using `system()` versus `execve()`)

- First we must configure our environment so we can replicate the exploit. To do so, we need to create a file that cannot be read by the default seed user.

```bash
# Create the file
$ touch protected.txt

# Change the owner of the file to root
$ sudo chown root protected.txt

# Change file permissions, so the owner is root and only them can write and read the file and so the others don’t have any permissions
$ sudo chmod 600 protected.txt

# Verify the permissions of the file
$ ls -l protected.txt
-rw------- 1 root seed 27 Oct 17 07:04 protected.txt
```

![File setup](/assets/LOGBOOK4/8_file_setup.png)
![File permissions](/assets/LOGBOOK4/8_file_permissions.png)

- We then must compile the given file `catall.c`. With the file compiled, we need to change the owner to `root` and assign the Set-UID permission (4755).

```bash
# Compile the program
$ gcc catall.c -o catall

# Change the owner of the compiled program to root
$ sudo chown root catall

# Assign the Set-UID permission (4755)
$ sudo chmod 4755 catall

# Verify the permissions and owner of the file
$ ls -l catall
-rwsr-xr-x 1 root seed 17008 Oct 16 12:35 cap_leak
```

![Program Compilation](/assets/LOGBOOK4/8_program_compilation.png)

- After preparing the environment, we run the program as a normal user (in our case as `seed`) with the `protected.txt` file we previously created.

```bash
# Run the program
$ ./catall protected.txt
/bin/cat: protected.txt: Permission denied
```

- A `Permission denied` message is shown because we previously changed the file permissions so that only the owner could read it

![Program output](/assets/LOGBOOK4/8_permission_denied.png)

- Then, we run the program again but this time, additionally to the file name we also add the command `rm protected.txt` to delete the file.

- The same message as before is shown but now a question is shown to confirm that we want to delete the file.

![Delete file](/assets/LOGBOOK4/8_remove_file.png)

- Lastly, we check if we successfully removed the file.

![File successfully deleted](/assets/LOGBOOK4/8_file_deleted.png)

- As it no longer exists, we proved that, through `system()`, user input can influence command lines, allowing shell injection. We conclude that `system()` is very dangerous with untrusted inputs.



# Question 3 - Task 9 (Capability Leaking)

## Environment Preparation

- First we must configure our environment so we can replicate the exploit. To do so, we need to create a file in a directory that's only writable by the root user, for example, the `/etc` directory which will be used in this replication.

```bash
# Create the file
$ sudo touch /etc/zzz

# Change file permissions, so only the owner (in this case the root user) can write and the others only reaf
$ sudo chmod 0644 /etc/zzz

# Verify the permissions of the file
$ ls -l /etc/zzz
-rw-r--r-- 1 root root 0 Oct 16 12:50 /etc/zzz
```

![Image 1](/assets/LOGBOOK4/image1.png)
![Image 2](/assets/LOGBOOK4/image2.png)

- We then must compile the given file `cap_leak.c`. With the file compiled, we need to change the owner to `root` and assign the Set-UID permission (4755).

```bash
# Compile the program
$ gcc cap_leak.c -o cap_leak

# Change the owner of the compiled program to root
$ sudo chown root cap_leak

# Assign the Set-UID permission (4755)
$ sudo chmod 4755 cap_leak

# Verify the permissions and owner of the file
$ ls -l cap_leak
-rwsr-xr-x 1 root seed 17008 Oct 16 12:35 cap_leak
```

![Image 3](/assets/LOGBOOK4/image3.png)

> The `s` in the user permissions represents the active Set-UID bit, which means that when a normal users executes the file, it will run with as root.

## Evidence of Execution

- After preparing the environment, we run the program as a normal user (in our case as `seed`).

- This program should open the `/etc/zzz`, then it should print its file descriptor value and then launches a new shell within the program.

```bash
$ ./cap_leak
fd is 3
$
```

![Image 4](/assets/LOGBOOK4/image4.png)

- The program reports that the file descriptor (fd) associated with `/etc/zzz` is 3. We are now in a new shell which, although running with our normal user permissions, has inherited this already-opened fd.

- After that, and using this new shell, we insert something into the `/etc/zzz` file using the file descriptor value 3 and the `echo` command.

```bash
$ echo "Hello malicious content ahead" >&3
```

- Then, we check if these steps were successful by verifying the contents of the file:

```bash
$ cat /etc/zzz
Hello malicious content ahead
```

![Image 5](/assets/LOGBOOK4/image5.png)

- The message was written successfully, proving that it was possible to bypass the file system's permissions by exploiting the capability leaking vulnerability.

## Technical Explanation

The capability leaking vulnerability occurs when a process with high privileges acquires access to a restricted resource and fails to release it before reducing its own privileges. It works like this:

- The `cap_leak` program runs with the UID of root due to the Set-UID bit. Firstly, the program calls `open("/etc/zzz", O_RDWR | O_APPEND)` which runs as root and as such, the operating system authorizes the operation and returns a file descriptor (fd, in our case 3) that represents the "capability" to read and write to the `/etc/zzz` file. This file descriptor is the privileged resource that is exploited.

- Right after, the program calls `setuid(getuid())`. This function changes the process's UIDs to that of the user who ran it, permanently revoking its root privileges.

- The crucial point of the vulnerability is that the `setuid()` call does not affect already-open file descriptors. The fd 3 remains a valid and functional handle to the `/etc/zzz` file, maintaining the write permissions that were granted when the process was still root.

- When the program executes `execve("/bin/sh", ...)`, the new shell process inherits all open file descriptors from its parent process. Which means, the normal user's shell, despite being unprivileged, now possesses an fd with write permission to a root-owned file. The file system permission checks were already passed at the time of the `open()` call. Writing to the fd does not trigger new checks, allowing the UID restrictions to be bypassed.

## Mitigation Measures

There are several ways to prevent these types of vulnerabilities in Set-UID programs:

- Close all file descriptors opened with elevated privileges before downgrading privileges or executing an external program. For example, adding `close(fd);` before the `setuid()` call.

- Always get resources with the least amount of privileges.

- Clean all capabilities with `cap_set_proc()` and avoid using `setuid()` when possible.

- Avoid invoking shells from within the program itself.

## Conclusion

- These tasks allowed us to discover the problems of privilege escalation by logical errors in a Set-UID program. All processes with elevated privileges must be dropped properly and safely.