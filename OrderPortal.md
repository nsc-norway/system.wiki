# Order portal setup instructions

- Install dependencies:
  - tornado, pyyaml and markdown from pip
  - CouchDB: on Cent6 have to use source installation. See guides online.

- Create a database in couch: 
  - temporarily configure couchdb to listen to an external interface, see /usr/local/etc/couchdb/local.ini  >> bind_address
  - Log on to web UI at http://<server>:5984/_utils/index.html 
  - Create database orderportal_nsc
  - Configure couchdb to only accept connections on localst
- Needed files:
  - Code: git repo
  - Config file: settings.yaml
  - Site files: Misc. yaml files.
  - Client-side dependencies: jquery-ui, jQuery, etc. See email from Per; stored in <git repo>/orderportal/static/


