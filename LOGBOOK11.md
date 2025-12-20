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



# Task 5 - Launching a Man-In-The-Middle Attack



# Task 6 - Launching a Man-In-The-Middle Attack with a Compromised CA

