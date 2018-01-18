# LIMS server certificate renewal

The first step is to generate a certificate signing request (CSR) and corresponding key. The CSR must be sent to the www-drift group at UiO, via a Nettskjema given below, and the response time is typically a few days.

After receiving the response, the cert must be installed in Apache and JBoss (Apache handles the web-UI and JBoss handles the operations UI).

The server sandbox-lims.sequencing.uio.no is used as an example below. If operating on a different server, the commands should never contain sandbox-lims.sequencing.uio.no.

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

    scp <path>/*.crt sandbox-lims.sequencing.uio.no:/tmp/

## Installation for Apache httpd

The Clarity-specific Apache configuration is located in `/etc/httpd/conf.d/clarity.conf`. This includes some lines to specify which certificate files to use:

    SSLCertificateFile /etc/httpd/sslcertificate/ssl.crt
    SSLCertificateKeyFile /etc/httpd/sslcertificate/private.key
    SSLCertificateChainFile /etc/httpd/sslcertificate/ca.crt

The file names may be different, depending on what was used when installing the server. Now is a good time to back up the old certs and move them out of the way. Referreing to the previous file names and configuration items, the correct files should now be:

    # cd /etc/httpd/sslcertificate
    # cp /tmp/DigiCertCA.crt ca.crt
    # cp /tmp/sandbox-lims_sequencing_uio_no.crt ssl.crt
    # chmod go-rwx private.key
    # chown apache private.key

The directory might look like this:

    -rwxr-xr-x 1 root   root 1818 Jan 18 15:28 ca.crt
    -rw------- 1 apache root 1704 Jan 18 15:29 private.key
    -rwxr-xr-x 1 root   root 1900 Jan 18 15:28 ssl.crt

To test it, restart htttpd: `/etc/init.d/httpd restart`. Note though, that this may fail catastrophically, so make sure nobody is using the server at the time. It is fine to update the Apache cert before dealing with the Java keystore (next section). Now you can open up the site in a browser and inspect the certificate. Check that it is valid, and that the expiry date is correct.

## Installation of certificate for JBoss

The process is described here: https://genologics.zendesk.com/hc/en-us/articles/213973423-Creating-a-Java-Keystore-SSL-Certificate-for-Clarity-LIMS . Since we requested a cert for Apache, not JBoss, we can't use this guide, which makes a CSR with keytool. Instead, we must create a p12 package with both the private key and the certificates, then import that into the keystore.

As of early 2018, we don't have the actual root CA in the two .crt files. The chain is:

    DigiCert Assured ID Root CA
    \   TERENA SSL CA 3
        \   sandbox-lims.sequencing.uio.no (the server in question)

The additional certificate file, DigiCertCA.crt doesn't contain the DigiCert Root CA, but it contains an intermediate CA certificate signed by the root, for the TERENA CA. To inspect the crt issue:

    openssl x509 -text -noout -in DigiCertCA.crt

### Getting the root CA
So we need to get a hold of the root CA. This has already been done for the root "DigiCert Assured ID Root CA", and it's placed in `/root/ssl/DigiCertAssuredIDRootCA.crt`. Here is how to get it (if the root has changed, etc):

It can be exported from the browser, which already has this well known root CA installed. Assuming you already installed the Apache cert, go to the LIMS web-UI, inspect the certificate chain, and choose Export on the root certificate (DigiCert Assured ID Root CA).

### Prepare the certificate package

We need a "certificate chain" file, containing the root CA and the intermediate CA. This can be created with cat:

    cat /root/ssl/DigiCertAssuredIDRootCA.crt ca.crt > chain.pem

(The source files are described above) The following command will export the key, cert and CA into a file in /tmp:

    openssl pkcs12 -export -in ssl.crt -inkey private.key -chain -CAfile chain.pem -out /tmp/keystore.p12

The password to use is given in the Zendesk page linked at the beginning of this section (JBoss). Third point in the blue box. It is important to use this password, and not just any password.

### Install a new keystore

First stop JBoss:

    /etc/init.d/jboss stop

Move the old JBoss keystore out of the way -- we will be replacing it!

    mv /opt/gls/clarity/jboss-4.2.3.GA/server/default/conf/keystore /opt/gls/clarity/jboss-4.2.3.GA/server/default/conf/keystore.bak

Now the certificate can be imported into the keystore:

    su - glsjboss -c '/opt/gls/jdk8/jdk1.8.0_20/bin/keytool -importkeystore -srckeystore /tmp/keystore.p12 -srcstoretype PKCS12 -destkeystore /opt/gls/clarity/jboss-4.2.3.GA/server/default/conf/keystore'

Enter the password again as many times as prompted.

Important: **now remove /tmp/keystore.p12**. It is no longer needed, and it contains sensitive information, the private key.

Now start JBoss again and validate that there are not too many stack traces in the log output:

    /etc/init.d/jboss start
    /etc/init.d/jboss log

After JBoss has stared, the following command can be used to inspect the cert of the JBoss service (run on the server itself, or substitute $HOSTNAME for something else):

    echo | openssl s_client -showcerts -servername ${HOSTNAME} -connect ${HOSTNAME}:3873  | openssl x509 -inform pem -noout -text

The following messages are _expected_. Their absence indicates a problem (possible the certification chain is not present):

    verify error:num=19:self signed certificate in certificate chain
    140735538430856:error:14082174:SSL routines:ssl3_check_cert_and_algorithm:dh key too small:s3_clnt.c:3641:

Check that the validity is the new date.

Even if this works, there could be errors. Then start the Ops. interface and watch out for errors in the JBoss log too. If login works, then the cert is probably correct.

## That's it. New certificate installed :)