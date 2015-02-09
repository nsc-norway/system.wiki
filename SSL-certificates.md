First, generate a key pair and get a certificate for it. Follow the instructions in:

* http://www.uio.no/tjenester/it/sikkerhet/ssl/kokebok.html

Then set up an SSL proxy. This is described on the Genologics support page, but there are some differences:

* https://genologics.zendesk.com/entries/63124229-Clarity-LIMS-Installation-Procedure#ssl-proxy

1. Generate the key pair
2. Use the Genologics clarity.conf file, but fix some issues with it

    #Configuration for Clarity LIMS with Apache Proxy and SSL
    
    <VirtualHost ous-lims.ous.nsc.local:443>
    ServerName ous-lims.ous.nsc.local
    SSLEngine on
    SSLProxyEngine on
    SSLCertificateFile /etc/pki/tls/certs/httpd.pem
    SSLCertificateKeyFile /etc/pki/tls/private/httpd.pem
    SSLCertificateChainFile /etc/ipa/ca.crt
    ProxyPass /clarity https://ous-lims.ous.nsc.local:8443/clarity
    ProxyPassReverse /clarity https://ous-lims.ous.nsc.local:8443/clarity
    ProxyPass /glsstatic https://ous-lims.ous.nsc.local:8443/glsstatic
    ProxyPassReverse /glsstatic https://ous-lims.ous.nsc.local:8443/glsstatic
    ProxyPass /GLS https://ous-lims.ous.nsc.local:8443/GLS
    ProxyPassReverse /GLS https://ous-lims.ous.nsc.local:8443/GLS
    ProxyPass /lablink https://ous-lims.ous.nsc.local:8443/lablink
    ProxyPassReverse /lablink https://ous-lims.ous.nsc.local:8443/lablink
    ProxyPass /api https://ous-lims.ous.nsc.local:8443/api
    ProxyPassReverse /api https://ous-lims.ous.nsc.local:8443/api
    
    Redirect / https://ous-lims.ous.nsc.local/clarity/
    </VirtualHost>
    
    # Redirect to https
    <VirtualHost ous-lims.ous.nsc.local:80>
    Redirect / https://ous-lims.ous.nsc.local/clarity/
    </VirtualHost>