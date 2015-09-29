You can dictate the port Tomcat listens on by editing conf/server.xml in the Tomcat directory.  By default Tomcat listens on port 8080.  You can search in server.xml for '<Connector port="8080"' and change 8080 to the port number of your choice.  You'll need to restart Tomcat after making this change.

You should create a user and password for the BIRT Machine REST Server.  Do this by editing conf/tomcat-users.xml.  It contains instructions but here is an example line to add to the end of the file:

```
<user username="steve" password="foobar" roles="manager-gui,report"/>
```

The optional manager-gui role allows steve to access the Tomcat manager page located at /manager/html.  The report role allows steve to access the BIRT Machine REST Server.  This change also requires restarting Tomcat.