### Order portal setup notes

## 1. Install httpd

    yum install httpd mod_ssl

Configure httpd: create a config file in `/etc/httpd/conf.d/portal.conf`:

	# Configuration for NSC deployment of SciLife's order portal
	
	<VirtualHost portal.sequencing.uio.no:443>
		SSLEngine on
		SSLProxyEngine on
		SSLCertificateKeyFile /etc/pki/tls/private/portal.sequencing.uio.no.key
		SSLCertificateFile /etc/pki/tls/portal_sequencing_uio_no_916096/portal_sequencing_uio_no.crt
		SSLCertificateChainFile /etc/pki/tls/portal_sequencing_uio_no_916096/DigiCertCA.crt
	
		ProxyPass / http://localhost:8882/
		ProxyPassReverse / http://localhost:8882/
	</VirtualHost>
	
	<VirtualHost portal.sequencing.uio.no:80>
		Redirect / https://portal.sequencing.uio.no/
	</VirtualHost>

Also install the private key and certs referenced in this config file (This will have to be requested from a certification authority if it's a new server).

Confirm server gives a HTTP 503 (expected until we get tornado going): `curl https://portal.sequencing.uio.no` (the point is that it responds to requests, with a valid SSL cert).

## CouchDB

Enable the repo and install: http://docs.couchdb.org/en/latest/install/unix.html#installation-using-the-apache-couchdb-convenience-binary-packages. On RHEL7, the string $releasever must be replaced by 7, because the package is designed for CentOS.

    yum install couchdb

Follow the initial setup instructions. To access the web interface use ssh forwarding, `ssh -L5984:localhost:5984 portal.sequencing.uio.no`. 

Migrate the database in. This was done using `/opt/couchdb/bin/couchup` when moving to RHEL 7.

In the UI, after setup, create a user for the portal application:
  - Enter the `_users` database and create a document (!)

This will create a user called "portal":

	{
	    "_id": "org.couchdb.user:portal",
	    "name": "portal",
	    "type": "user",
	    "roles": [],
	    "password": "xxxxx"
	}




## Create install directory

   mkdir /opt/nsc

Check out the OrderPortal repo here, which will act as the installed application. Also create the site directory. The site directory holds our local modifications and settings. It will probably never have to be remade, just copied from the previous server or a backup.

	[paalmbj@portal ~]$ ls -la /opt/nsc/
	total 20
	drwxrwxr-x. 4 root    nsc-ous-admin  101 Aug 22 16:05 .
	drwxr-xr-x. 7 root    root            70 Aug 22 14:52 ..
	drwxr-xr-x. 4 paalmbj paalmbj       4096 Aug 22 15:24 OrderPortal
	drwxr-xr-x. 2 paalmbj paalmbj       4096 Aug 22 15:24 portal-site-nsc
	-rwxrwxr-x. 1 paalmbj paalmbj        193 Apr  7  2016 run_debug.sh
	-rwxrwxr-x. 1 paalmbj paalmbj        211 Apr  7  2016 run_messenger.sh
	-rwxrwxr-x. 1 paalmbj paalmbj        209 Apr  7  2016 run.sh



## Install dependencies:

At any time, the application can be invoked manually, to test if it is ready. This file `run.sh` can be used to start it:

	#!/bin/sh
	export PYTHONPATH=/opt/nsc/OrderPortal
	cd /opt/nsc/OrderPortal/orderportal
	python /opt/nsc/OrderPortal/orderportal/app_orderportal.py -s /opt/nsc/portal-site-nsc/settings.yaml

Yum packages:

  - python-tornado PyYAML 

Pip packages: First install pip: 

    sudo yum install python-pip 

Pip install works (!?!) even in the firewall zone (otherwise, use proxy server).

    CouchDB

TODO: This is as far as I got. Install OpenPYXL.


  - tornado, pyyaml and markdown from pip
  - Undeclared dependency in markdown pip package? Also install importlib.
  - CouchDB: on Cent6 have to use source installation. See guides online.

- Create a database in couch: 
  - temporarily configure couchdb to listen to an external interface, see /usr/local/etc/couchdb/local.ini  >> bind_address
  - Log on to web UI at http://<server>:5984/_utils/index.html 
  - Create database orderportal_nsc
  - Configure couchdb to only accept connections on localst (revert configuration)

- Needed files:
  - Code: git repo
  - Config file: settings.yaml
  - Site files: Misc. yaml files.
  - Client-side dependencies: jquery-ui, jQuery, etc. See email from Per; stored in <git repo>/orderportal/static/

I do the following layout for now:
All order portal files under ''/var/portal''.
 - Git repo -> /var/portal/OrderPortal (where OrderPortal is the root folder of git repo)
 - Config file -> /var/portal/settings.yaml
 - Site files -> /var/portal/site

Site files could be copied from existing tests, will be the same.

- Install a "path" file to put order portal on the path: ''/usr/lib64/python2.7/site-packages/orderportal.pth'':

    /var/portal/OrderPortal

- Edit config file.
- Run the database init script (if creating a new install):

    python /var/portal/OrderPortal/orderportal/scripts/init_database.py -s /var/portal/settings.yaml

- Start the portal (test):

    cd /var/portal/OrderPortal/orderportal
    python app_orderportal.py -s /var/portal/settings.yaml



