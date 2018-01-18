# LIMS server certificate renewal

The first step is to generate a certificate signing request and corresponding key. This can be done as the root used (so it's easy for someone else to take over next time).

## CSR generation

This is described here: http://www.uio.no/english/services/it/security/certificates/ssl.html

Login as root: `sudo -i`. Go into /root/ssl. There may already be a ${HOSTNAME}.cnf, otherwise create it according to the spec on the UiO website.




