## Configure per file
``` yml
server:
# the port for the http server
  port: 80
  ssl:
# if https should be enabled
    enabled: false
# when https is enabled, then redirect to https if site is accessed by http
    redirecttohttps: true
# the https port
    port: 443
# the cert file (leave empty when using letsencrypt)
    CertFile:
# the cert key (leave empty when using letsencrypt)
    CertKey: 
    letsencrypt:
# if the certificate should be requested from letsencrypt
      enabled: false
# if you accept the tos from letsencrypt
      accepttos: false
# the directory of the cache from letsencrypt
      cache: certs
# the hosts for which letsencrypt should request certificates
      hosts:
      - mydomain.tld
      - myotherdomain.tld
# for database see (configure database section)
database:
  dialect: sqlite3
  connection: gotify.db
# on database creation, gotify creates an admin user
defaultuser:
# the username of the default user
  name: admin
# the password of the default user
  pass: admin
# the bcrypt password strength (higher = better but also slower)
passstrength: 10
```
## Configure per Environment

``` bash
export GOTIFY_SERVER_PORT=80
export GOTIFY_SERVER_SSL_ENABLED=false
export GOTIFY_SERVER_SSL_REDIRECTTOHTTPS=true
export GOTIFY_SERVER_SSL
export GOTIFY_SERVER_SSL
export GOTIFY_SERVER_SSL
```