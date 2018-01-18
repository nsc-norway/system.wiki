# LIMS server certificate renewal

The first step is to generate a certificate signing request and corresponding key. This can be done as the root used (so it's easy for someone else to take over next time).

## CSR generation

This is described here: http://www.uio.no/english/services/it/security/certificates/ssl.html

Login as root: `sudo -i`. Go into /root/ssl. There may already be a ${HOSTNAME}.cnf, otherwise create it according to the spec on the UiO website.

The following command will overwrite any existing files. This is usually OK, as the files in `/root/ssl` will have been copied elsewhere.

    openssl req -new -config ${HOSTNAME}.cnf -keyout ${HOSTNAME}.key -out ${HOSTNAME}.csr

Show the CSR:

    openssl req -text -noout -verify -in ${HOSTNAME}.csr

May want to grep for foo, to make sure no UiO example strings remain,

    openssl req -text -noout -verify -in ${HOSTNAME}.csr | grep foo

Cat the CSR and use the order form: https://nettskjema.uio.no/answer/74868.html (also linked from the documentation above).

The private key is now stored in root's home directory. Make sure that root's home directory is not readable by "others", the last three permission bits should be `-`:

    # ls -ld /root
    dr-xr-x---. 10 root root 4096 Jan 18 13:27 .
