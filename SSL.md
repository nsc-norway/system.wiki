# LIMS server certificate renewal

The first step is to generate a certificate signing request (CSR) and corresponding key. This can be done as the root used (so it's easy for someone else to take over next time). The response time for a CSR is typically a few days.

## CSR generation

This is described here: http://www.uio.no/english/services/it/security/certificates/ssl.html

Login as root: `sudo -i`. Go into /root/ssl. There may already be a ${HOSTNAME}.cnf, otherwise create it according to the spec on the UiO website.

The following command will overwrite any existing files. This is usually OK, as the files in `/root/ssl` will have been copied elsewhere.

    openssl req -new -config ${HOSTNAME}.cnf -keyout ${HOSTNAME}.key -out ${HOSTNAME}.csr

Show the CSR:

    openssl req -text -noout -verify -in ${HOSTNAME}.csr

May want to grep for foo, to make sure no UiO example strings remain,

    openssl req -text -noout -verify -in ${HOSTNAME}.csr | grep foo

Cat the CSR and use the order form: https://nettskjema.uio.no/answer/74868.html (also linked from the documentation above). We need a certificate for Apache AND JBoss. Apache uses a standard format for the certificates, which works with openssl, so we can choose Apache when prompted in the form (then convert later).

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

    scp *.crt sandbox-lims.sequencing.uio.no:/tmp/

## Installation for Apache httpd

