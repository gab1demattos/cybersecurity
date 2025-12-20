# Setup Environment

We first need to setup our environment for this lab by running the web server needed. We can do that by running `dcup` in the Labsetup folder.

We also need to add these lines to the `/etc/hosts` file to map the hostname `www.bank32.com` and `www.monteiro2025.com` (the guide says it should be the student's last name and current year together) to the web server container (`10.9.0.80`).

```bash
10.9.0.80 www.bank32.com
10.9.0.80 www.monteiro2025.com
```

This is the result:

![Image 1](/assets/LOGBOOK11/11_1.png)


# Task 1 - Becoming a Certificate Authority (CA)

The goal of this is to make ourselves a root CA by creating a configuration file and generating a self-signed certificate.

First, we need to copy the default Configuration File to our current directory, so that we can modify it in order to use OpenSSL to create certificates.

In preparation of the default Configuration File, we must:
- uncomment the `unique_subject = no` line in order to allow creation of certifications with the same subject,
- follow the directory structure defined in the file, by creating the directories `demoCA/certs`, `demoCA/crl` and `demoCA/newcerts`,
- create an empty `index.txt` file,
- put the number 1000 in the `serial` file.

![Image 2](/assets/LOGBOOK11/11_2.png)

Then, we are ready to generate a self-signed root certificate for our CA, by running the command provided in the guide (with the subject information and password):

![Image 3](/assets/LOGBOOK11/11_3.png)

Lastly, we take a look at the decoded content of the X509 certificate and the RSA key, obtaining the following information:

![Image 4](/assets/LOGBOOK11/11_4.png)

```bash
[12/19/25]seed@VM:~/PKI$ openssl rsa -in ca.key -text -noout
Enter pass phrase for ca.key:
RSA Private-Key: (4096 bit, 2 primes)
modulus:
    00:f0:31:ac:15:84:93:29:e1:f7:89:a4:d7:73:13:
    [...]
    35:6e:fd
publicExponent: 65537 (0x10001)
privateExponent:
    00:b0:e3:63:df:d4:ea:ac:05:85:cf:10:5e:ba:98:
    [...]
    ac:6e:01
prime1:
    00:f9:60:07:a2:a6:55:34:d9:7a:e0:e2:29:d0:24:
    [...]
    d6:51
prime2:
    00:f6:93:33:f2:fe:a2:11:62:61:ce:20:51:35:e3:
    [...]
    26:ed
exponent1:
    00:82:c9:fe:b7:2b:8d:9c:be:43:58:16:c5:df:48:
    [...]
    cd:41
exponent2:
    00:b2:e0:e7:77:09:33:19:d9:7d:8a:c3:f7:26:58:
    [...]
    85:a1
coefficient:
    00:d2:89:ad:5e:27:0f:27:e5:a2:31:66:e5:26:cc:
    [...]
    9f:2f
```

This allows us to answer the questions in the guide.
- The part of the certificate that indicates this is a CA’s certificate is `Basic Constraints: critical CA:TRUE`.
- The part of the certificate that indicates this is a self-signed certificate is the fact that parameters `Issuer` and `Subject` are the same.
- Identification of RSA Element values:

    - **Modulus (`n`) -** Start: 00:f0:31:ac...
    - **Public Exponent (`e`) -** Value: 65537 (0x10001)
    - **Private Exponent (`d`) -** Start: 00:b0:e3:63...
    - **Prime 1 (`p`) -** Start: 00:f9:60:07...
    - **Prime 2 (`q`) -** Start: 00:f6:93:33...


# Task 2 - Generating a Certificate Request for Your Web Server

In this task, a company (`Monteiro2025`) wants a certificate. The goal is to generate a public/private key pair and a "Certificate Signing Request" (CSR) containing their identity.

We need to generate a CSR for our web server (`www.monteiro2025.com`). We should include Subject Alternative Names (SANs) so the certificate works for multiple URL aliases (like `monteiro2025A.com` and `monteiro2025B.com`), which is a requirement for later tasks.

![Image 5](/assets/LOGBOOK11/11_6.png)


# Task 3 - Generating a Certificate for your server

The goal of this task is to sign the request (CSR) created in Task 2, turning the request into a valid X.509 certificate.

By default, OpenSSL ignores extensions (like the SANs we added in Task 2) for security reasons. We must manually enable this in our configuration file by uncommenting the line `copy_extensions = copy`.

We can then provide the CA's signature to the CSR file to form a certificate by running the given command:

![Image 6](/assets/LOGBOOK11/11_7.png)

We then run the following command to make sure the alternative names are included in the certificate:

```bash
openssl x509 -in server.crt -text -noout
```

We were successful, as we can see from the output the alternative names are in the `X509v3 Subject Alternative Name` parameter.

![Image 7](/assets/LOGBOOK11/11_8.png)


# Task 4 - Deploying Certificate in an Apache-Based HTTPS Website

The goal of this task is to install the certificates generated in Task 3 into the Apache web server and verify that the HTTPS connection works.

Because the container cannot see files in our home directory we must place them in the shared folder.
On our VM we copy files `server.crt` and `server.key` into the `volumes` sub-folder located inside our Labsetup directory.

```bash
cp server.crt server.key Labsetup/volumes/
```

We then have to edit the already provided file `bank32_apache_ssl.conf` to set up an HTTPS site, so that it matches our HTTPS site:
- We change the server name and alias respectively to `www.monteiro2025.com`, `www.monteiro2025A.com` and `www.monteiro2025B.com`
- We update the `VirtualHost` block to point to your files in the shared volume.

![Image 8](/assets/LOGBOOK11/11_9.png)

The Apache server is not automatically started in the container, so we have to manually start it and enter the password to unlock the private key:

```bash
service apache2 start
```
To check if our site is working, we open Fixefox on our VM and search `https://www.monteiro2025.com`. As we can see, we received a `Warning: Potential Security Risk Ahead`, because our CA is not yet in the list of certificates that are accepted by Firefox.

![Image 9](/assets/LOGBOOK11/11_10.png)

To fix this, we must tell Firefox to trust our Root CA:
- We go to **Preferences** -> **Privacy & Security** -> **View Certificates**,
- Choose **Import**,
- Select our `ca.crt` file,
- Select the option **Trust this CA to identify web sites**.

After this, Firefox trusts our certificate and we can see that the result is a secure and trusted connection.

![Image 10](/assets/LOGBOOK11/11_11.png)


# Task 5 - Launching a Man-In-The-Middle Attack

The goal of this task is to see how a PKI can defeat a MITM attack.

First, we have to configure our Apache server to respond to requests for `www.example.com`, but using our existing certificate (`www.monteiro2025.com`).

We edit the file `bank32_apache_ssl.conf` by adding a new `Virtual Host` block, redirecting the user to show them our content and use our keys when they search for `www.example.com`.

![Image 11](/assets/LOGBOOK11/11_12.png)

We save the file and restart Apache by running:

```bash
service apache2 restart
```

Now we need that, when the victim’s machine tries to find out the IP address of the target web server, it gets the IP address of our web server instead. 

To emulate the result of a DNS Cache Poisoning attack we modify the victim’s machine’s `/etc/hosts` file by mapping the hostname `www.example.com` to our malicious web server (`10.9.0.80`).

Lastly, when we try to access `https://www.example.com` on Firefox we see the same security warning we received before. 

![Image 12](/assets/LOGBOOK11/11_13.png)

This happens because, even though our Root CA is trusted, the browser blocks the connection because of a Common Name (CN) Mismatch.

The Browser asked for `www.example.com` and the certificate said it was from `www.monteiro2025.com`. Therefor, since the names do not match, the browser identifies this as a potential attack and prevents the user from landing on the fake site.

We conclude that possessing a valid certificate for one site does not allow us to impersonate other sites.


# Task 6 - Launching a Man-In-The-Middle Attack with a Compromised CA

The goal of this task is to successfully simulate a MITM attack, assuming the root CA we created in Task 1 was commpromised due to an attacker stealing the private key.

First we need to create a fake certificate for `www.example.com` using the compromised CA key.

We need to generate a new CSR for our target website, `www.example.com`, and sign it using the stolen CA key, `ca.key`.

![Image 13](/assets/LOGBOOK11/11_14.png)

Now that we have a valid certificate for `www.example.com` signed by your trusted root CA, we must configure our malicious web server to use this specific fake certificate.

We have to copy the new keys to the shared volume so the container can access them and and edit the configuration file by updating the file paths to point to our new forged keys:

![Image 14](/assets/LOGBOOK11/11_15.png)

Then, we restart Apache and execute the attack by searching `https://www.example.com` on Firefox.

This time we don't see the security warning. The page loads successfully and shows the content of `Monteiro2025`.

![Image 15](/assets/LOGBOOK11/11_16.png)

This works because:
- The browser receives the certificate for `www.example.com` and sees the issuer is "Model CA",
- The browser trusts the signature given that we manually added "Model CA" to Firefox's trust store in Task 4,
- The certificate's Common Name (`www.example.com`) matches the URL in the address bar.

We conclude that if a root CA is compromised, the entire PKI trust model is broken. An attacker can create certificates for any domain, and users won't be able to distinguish the fake site from the real one.