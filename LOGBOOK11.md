# Setup Environment

We first need to setup our environment for this lab by running the web server needed. We can do that by running `dcup` in the Labsetup folder.

We also need to add these lines to the `/etc/hosts` file to map the hostname `www.bank32.com` and `www.monteiro2025.com` (the guide says it should be the student's last name and current year together) to the web server container (`10.9.0.80`).

```bash
10.9.0.80 www.bank32.com
10.9.0.80 www.monteiro2025.com
```

This is the result:

![Image 1](/assets/LOGBOOK11/11_1.png)

# Task 1

Identification of RSA Elements:
- Modulus (`n`):Start: 00:f0:31:ac...
- Public Exponent (`e`):Value: 65537 (0x10001)
- Private Exponent (`d`): Start: 00:b0:e3:63...
- Prime 1 (`p`): Start: 00:f9:60:07...
- Prime 2 (`q`): Start: 00:f6:93:33...