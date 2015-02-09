First, generate a key pair and get a certificate for it. Follow the instructions in:

* http://www.uio.no/tjenester/it/sikkerhet/ssl/kokebok.html

Make sure that the private key (.key) is not readable by others. Ideally, run the openssl commands in a directory which is only accessible to your user. 

Copy the .key into `/etc/pki/tls/private`. It should only be readable by root. (It actually doesn't matter where it's saved. Many sources also put it under `/etc/httpd`, but as of now, we have standardised on `/etc/pki`.)

    [paalmbj@cees-lims ~]$ ls -l /etc/pki/tls/private/
    total 4
    -rw-------. 1 root root 1704 Feb  9 15:22 cees-lims.sequencing.uio.no.key

As described in the UiO document, back up the private key, but encrypt it before it goes off the system. Use a really strong password, as it has to protect against an offline attack. Currently, encrypted backups are stored on Marius's computer.

After you get the .crt files, place the certificate file in `/etc/pki/tls/certs`.

***

Then set up an SSL proxy. This is described on the Genologics support page, but there are some differences.

* https://genologics.zendesk.com/entries/63124229-Clarity-LIMS-Installation-Procedure#ssl-proxy

1. Use the Genologics clarity.conf file, but fix this first:

Before # Redirect to https there should be a closing tag, `</VirtualHost>`. 

Set the path to the certificates correctly. Your