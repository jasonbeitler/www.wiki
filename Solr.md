I have seen a ton of peoples asking about Solr and how to setup at least basic auth and SSL. After pulling info from multiple sites, thought I should share my findings.

This assumes you have Solr installed and running.

### Solr SSL

<code>keytool -keystore keystore.js -import -alias RootCA -file RootCA.crt -trustcacerts </code>
<code>openssl req -nodes -new -keyout jetty.key -out jetty.csr</code>
<code>openssl pkcs12 -inkey jetty.key -in jetty.crt -export -out jetty.pkcs12</code>
<code>keytool -importkeystore -srckeystore jetty.pkcs12 -srcstoretype PKCS12 -destkeystore keystore</code>

Move the keystore.js to
<code> $sudo mv /opt/solr/server/etc/</code>

Then edit /opt/solr/server/etc/jetty-https-ssl.xml

<code><Set name="keyStore"><SystemProperty name="jetty.home" default="."/>/etc/PATHTOKEYSTORE</Set><Set name="keyStorePassword">PASSWORD of KEYSTORE</Set> </code>

Then edit /var/solr/solr.ini.s

<code>
# Uncomment to set SSL-related system properties
# Be sure to update the paths to the correct keystore for your environment
SOLR_SSL_KEY_STORE=etc/KEYSTORE NAME
SOLR_SSL_KEY_STORE_PASSWORD=PASSWORD
SOLR_SSL_TRUST_STORE=etc/KEYSTORE NAME
SOLR_SSL_TRUST_STORE_PASSWORD=PASSWORD
</code>

Then restart Solr, you will only be able to hit solr on https://ip:8983

### Basic Auth Setup

Edit /opt/solr/server/etc/jetty.xml and add the following at the bottom of the file.
<code>
<Call name="addBean">
<Arg>
<New class="org.eclipse.jetty.security.HashLoginService">
<Set name="name">Realm Name</Set>
<Set name="config"><SystemProperty name="jetty.home" default="."/>/etc/realm.properties</Set>
<Set name="refreshInterval">0</Set>
</New>
</Arg>
</Call>
Next edit /opt/solr/server/solr-webapp/webapp/WEB-INF/web.xml and add the following to the bottom.
<security-constraint>
<web-resource-collection>
<web-resource-name>Solr authenticated application</web-resource-name>
<url-pattern>/*</url-pattern>
</web-resource-collection>
<auth-constraint>
<role-name>core1-role</role-name>
</auth-constraint>
</security-constraint>
<login-config>
<auth-method>BASIC</auth-method>
<realm-name>Realm Name</realm-name>
</login-config>
</code>

Next create a file /opt/solr/server/etc/realm.properties and create users

<code>admin: yourPasswordHere,core1-role</code>

Restart solr and  you are good to go.