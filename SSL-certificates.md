First, generate a key pair and get a certificate for it. Follow the instructions in:

* http://www.uio.no/tjenester/it/sikkerhet/ssl/kokebok.html

Make sure that the private key (.key) is not readable by others. Ideally, run the openssl command in a directory which is only accessible to your user. 

Copy the .key into `/etc/pki/tls/private`. It should only be readable by root.

    [paalmbj@cees-lims ~]$ ls -l /etc/pki/tls/private/
    total 4
    -rw-------. 1 root root 1704 Feb  9 15:22 cees-lims.sequencing.uio.no.key

Then set up an SSL proxy. This is described on the Genologics support page, but there are some differences:

* https://genologics.zendesk.com/entries/63124229-Clarity-LIMS-Installation-Procedure#ssl-proxy

1. Generate the key pair
2. Use the Genologics clarity.conf file, but fix some issues with it

Before # Redirect to https there should be a closing tag, `</VirtualHost>`. 

Set the path to the certificates correctly.