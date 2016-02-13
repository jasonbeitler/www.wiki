I have seen a ton of peoples asking about Solr and how to setup at least basic auth and SSL. After pulling info from multiple sites, thought I should share my findings.

This assumes you have Solr installed and running.

### Solr SSL

`keytool -keystore keystore.js -import -alias RootCA -file RootCA.crt -trustcacerts`<BR>
`openssl req -nodes -new -keyout jetty.key -out jetty.csr`<BR>
`openssl pkcs12 -inkey jetty.key -in jetty.crt -export -out jetty.pkcs12`<BR>
`keytool -importkeystore -srckeystore jetty.pkcs12 -srcstoretype PKCS12 -destkeystore keystore`<BR>

Move the keystore.js to /opt/solr/server/etc/

Then edit /opt/solr/server/etc/jetty-https-ssl.xml

`<Set name="keyStore">`<BR>
`<SystemProperty name="jetty.home" default="."/>/etc/PATHTOKEYSTORE</Set>`<BR>
`<Set name="keyStorePassword">PASSWORD of KEYSTORE</Set>`<BR>


Then edit /var/solr/solr.ini.s

`# Uncomment to set SSL-related system properties`<BR>
`# Be sure to update the paths to the correct keystore for your environment`<BR>
`SOLR_SSL_KEY_STORE=etc/KEYSTORE NAME`<BR>
`SOLR_SSL_KEY_STORE_PASSWORD=PASSWORD`<BR>
`SOLR_SSL_TRUST_STORE=etc/KEYSTORE NAME`<BR>
`SOLR_SSL_TRUST_STORE_PASSWORD=PASSWORD`<BR>


Then restart Solr, you will only be able to hit solr on https://ip:8983

### Basic Auth Setup

Edit /opt/solr/server/etc/jetty.xml and add the following at the bottom of the file.

`<Call name="addBean">`<BR>
`<Arg>`<BR>
`<New class="org.eclipse.jetty.security.HashLoginService">`<BR>
`<Set name="name">Realm Name</Set>`<BR>
`<Set name="config"><SystemProperty name="jetty.home" default="."/>/etc/realm.properties</Set>`<BR>
`<Set name="refreshInterval">0</Set>`<BR>
`</New>`<BR>
`</Arg>`<BR>
`</Call>`<BR>


Next edit /opt/solr/server/solr-webapp/webapp/WEB-INF/web.xml and add the following to the bottom.

`<security-constraint>`<BR>
`<web-resource-collection>`<BR>
`<web-resource-name>Solr authenticated application</web-resource-name>`<BR>
`<url-pattern>/*</url-pattern>`<BR>
`</web-resource-collection>`<BR>
`<auth-constraint>`<BR>
`<role-name>core1-role</role-name>`<BR>
`</auth-constraint>`<BR>
`</security-constraint>`<BR>
`<login-config>`<BR>
`<auth-method>BASIC</auth-method>`<BR>
`<realm-name>Realm Name</realm-name>`<BR>
`</login-config>`<BR>


Next create a file /opt/solr/server/etc/realm.properties and create users

`admin: yourPasswordHere,core1-role`

Restart solr and  you are good to go.