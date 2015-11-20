###Setting the resource directory and adding extra memory

It is necessary to tell the server where to write temporary files.  Do this by defining the following system variable:

org.eclipse.birt.rip.resource.dir

You can do that by adding a line to the beginning of tomcat/bin/startup.sh.  Following is an example for Linux:

```
export CATALINA_OPTS="-Xms128m -Xmx512m -XX:MaxPermSize=256m  -Dorg.eclipse.birt.rip.resource.dir=/home/steve/Clients/Innovent/org.eclipse.birt.rip.resource"
```

and for Windows:

```
set "CATALINA_OPTS=-Xms128m -Xmx512m -XX:MaxPermSize=256m  -Dorg.eclipse.birt.rip.resource.dir=/home/steve/Clients/Innovent/org.eclipse.birt.rip.resource"
```

The -Xms, -Xmx and -XX:MaxPermSize parameters give the server a little extra memory to play with since it wil be generating BIRT reports.

###Changing the port

You can dictate the port Tomcat listens on by editing conf/server.xml in the Tomcat directory.  By default Tomcat listens on port 8080.  You can search in server.xml for '<Connector port="8080"' and change 8080 to the port number of your choice.  You'll need to restart Tomcat after making this change.

###Setting the user and password

You should create a user and password for the BIRT Machine REST Server.  Do this by editing conf/tomcat-users.xml.  It contains instructions but here is an example line to add near the end of the file, just above the end tag for tomcat-users:

```
<user username="steve" password="foobar" roles="manager-gui,report"/>
```

The optional manager-gui role allows steve to access the Tomcat manager page located at /manager/html.  The report role allows steve to access the BIRT Machine REST Server.  This change also requires restarting Tomcat.