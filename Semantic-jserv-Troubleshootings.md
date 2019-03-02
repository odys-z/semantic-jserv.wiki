# Troubleshootings
### Error: java.sql.SQLException: Name \[jdbc/inet-semantic\] is not bound in this Context. Unable to find \[jdbc\].
It's connection pool not configured correctly.

Here is an example (context.xml):

    <Context>
      <Resource name="jdbc/inet-semantic" global="jdbc/inet-semantic" 
  			auth="Container" type="javax.sql.DataSource"
  			maxActive="10" maxIdle="3" maxWait="10000"
  			username="user-name" password="*********" driverClassName="com.mysql.jdbc.Driver"
  			url="jdbc:mysql://...:3306/db-name?useSSL=true"
  			connectionProperties="useUnicode=yes;characterEncoding=utf8;autoReconnect=true;autoReconnectForPools=true" />
    </Context>

#### SEVERE: Servlet.service() for servlet [io.odysz.semantic.jserv.R.SQuery] in context with path [/semantic.jserv] threw exception [Servlet execution threw an exception] with root cause
    java.lang.ClassNotFoundException: io.odysz.transact.sql.parts.select.JoinTabl$1
	at org.apache.catalina.loader.WebappClassLoaderBase.loadClass(WebappClassLoaderBase.java:1343)
	at org.apache.catalina.loader.WebappClassLoaderBase.loadClass(WebappClassLoaderBase.java:1173)
	at io.odysz.transact.sql.parts.select.JoinTabl.sql(JoinTabl.java:60)
Try 
- mvn clean package -U
and
- eclipse -> right click project -> maven -> update project ... -> force update snapshot / release
 

# ClassNotFoundException
When starting jserv-sample, the demo server, depending classes are not found.

![JSingleton not found](https://github.com/odys-z/semantic-jserv/blob/master/docs/imgs/JSingleton%20not%20found.png)
![Html not found](https://raw.githubusercontent.com/odys-z/semantic-jserv/master/docs/imgs/Html%20not%20found.png)

This is probably the early version of semantic-jserv lib (semantic.jserv) is created as an web application and alwasys included in assemly as WAR even if the package method is changed to jar in semantic.jserv/pom.xml
![jserv always as war](https://raw.githubusercontent.com/odys-z/semantic-jserv/master/docs/imgs/jserv%20always%20as%20war.png)

If this happend, you may probably needing to export a jar file for deploying dependent web application.

Download semantic.jserv-x.x.x.jar from Maven or export one by yourself.


### solution
1. use "provide" scope,
see pom.xml/denpency semantic.jserv
2. export semantic.jserv.jar and include in bulid path/exports
Use semantic.jserv/jserv-rt.jardesc (double click in Eclipse) to export the jar lib.

### references:
- similar issue

https://stackoverflow.com/questions/21237339/java-lang-classnotfoundexception-org-springframework-web-context-contextloaderl
- maven scope

https://stackoverflow.com/questions/26975818/what-is-scope-under-dependency-in-pom-xml-for
- maven war dependency, there be be a better solution

https://stackoverflow.com/questions/1769586/maven-war-dependency 
