# JDBC

# ClassNotFoundException

![JSingleton not found](https://github.com/odys-z/semantic-jserv/blob/master/docs/imgs/JSingleton%20not%20found.png)
![Html not found](https://raw.githubusercontent.com/odys-z/semantic-jserv/master/docs/imgs/Html%20not%20found.png)

This is probably the early version of semantic-jserv lib (semantic.jserv) is created as an web application and alwasys included in assemly as WAR even if the package method is changed to jar in semantic.jserv/pom.xml
![jserv always as war](https://raw.githubusercontent.com/odys-z/semantic-jserv/master/docs/imgs/jserv%20always%20as%20war.png)

If this happend, you may probably needing to export a jar file for deploying dependent web application.

Use semantic.jserv/jserv-rt.jardesc (double click in Eclipse) to export the jar lib.
