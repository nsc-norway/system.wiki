# LIMS server certificate renewal

The first step is to generate a certificate signing request (CSR) and corresponding key. The CSR must be sent to the www-drift group at UiO, via a Nettskjema given below, and the response time is typically a few days.

After receiving the response, the cert must be installed in Clarity.

The server sandbox-lims.sequencing.uio.no is used as an example below. If operating on a different server, the commands should never contain sandbox-lims.sequencing.uio.no. This procedure assumes that you're running all commands locally on the server that you need the certificate for. It is definitely possible to generate the key and certificate somewhere else.

## CSR generation

This is described here: http://www.uio.no/english/services/it/security/certificates/ssl.html

Login as root: `sudo -i`. Go into /root/ssl. 

There may already be a ${HOSTNAME}.cnf, otherwise create it according to the spec on the UiO website. If there are any existing files apart from ${HOSTNAME}.cnf, you can move them to an archive location (archive/).

    openssl req -new -config ${HOSTNAME}.cnf -keyout ${HOSTNAME}.key -out ${HOSTNAME}.csr

It is not necessary to encrypt the private key like it says in the procedure. You need it in plaintext for the Clarity script later.

Show the CSR:

    openssl req -text -noout -verify -in ${HOSTNAME}.csr

May want to grep for foo, to make sure no UiO example strings remain,

    openssl req -text -noout -verify -in ${HOSTNAME}.csr | grep foo   # No output containing foo!

Cat the CSR and use the order form: https://nettskjema.uio.no/answer/74868.html (also linked from the documentation above). We need a certificate for Apache. Enter contact email: clarity-lims-it@sequencing.uio.no.


The private key is now stored in root's home directory. Make sure that root's home directory is not readable by "others"; the last three permission bits should be `-`:

    # ls -ld /root
    dr-xr-x---. 10 root root 4096 Jan 18 13:27 .


## After receiving the signed certificate

The certificate comes in a zip file, which looks like this when extracted:

    pcus307:pki paalmbj$ ls -l sandbox-lims_sequencing_uio_no_2509038/
    total 56
    -rwxr-xr-x@ 1 paalmbj  staff  1818 Jan 18 06:30 DigiCertCA.crt
    -rwxr-xr-x@ 1 paalmbj  staff  1210 Jan 18 06:30 INSTALL_INSTRUCTIONS.en.txt
    -rwxr-xr-x@ 1 paalmbj  staff  1222 Jan 18 06:30 INSTALL_INSTRUCTIONS.es.txt
    -rwxr-xr-x@ 1 paalmbj  staff  1329 Jan 18 06:30 INSTALL_INSTRUCTIONS.fr.txt
    -rwxr-xr-x@ 1 paalmbj  staff  1388 Jan 18 06:30 INSTALL_INSTRUCTIONS.it.txt
    -rwxr-xr-x@ 1 paalmbj  staff  1221 Jan 18 06:30 INSTALL_INSTRUCTIONS.lt.txt
    -rwxr-xr-x@ 1 paalmbj  staff  1900 Jan 18 06:30 sandbox-lims_sequencing_uio_no.crt

Transfer the .crt files to the server which needs the certificates. These are not security-sensitive files. Put them somewhere where your user has write access, e.g. tmp:

    scp <path>/*.crt sandbox-lims.sequencing.uio.no:/tmp/

## Verify certificate chain file

1. View certificate ( could someone please help me fix this markup, what's wrong?)

    # openssl x509 -in certificate.crt -text -noout

2. Validate certificate chain. DigiCertCA.crt contains an intermediate certificate.

    # openssl verify -untrusted DigiCertCA.crt dev-lims.sequencing.uio.no
    dev-lims.sequencing.uio.no.crt: OK

## Installation

Refer to this document on Zendesk for how to install new certs:

https://genologics.zendesk.com/hc/en-us/articles/213990943-Installing-a-Purchased-SSL-TLS-Certificate

    [root@doclarity04 ~]# cd /opt/gls/clarity/config/
    [root@doclarity04 config]# bash installCertificates.sh
    Java KeyTool detected
        This script will prompt you to supply the required SSL Certificates for your ClarityLIMS server.
        These files include:
        - A private key file and signed Certificate file for use by apache.
        - Optionally, depending on the organization that signs your Certificate, you may receive a 'Chain' file.
    Enter the full path to the SSL Private Key for your server:/tmp/certs/private.key
    Enter the full path to the Apache Certificate for your server - This is the Certificate signed by the SSL Vendor or     Certificate Authority:/tmp/certs/customer_domain.crt
    Enter the full path to the SSL Vendor Chain file:/tmp/certs/intermediate.crt
    INFO: Testing Apache
    Syntax OK
    Apache Proxy is ready 
