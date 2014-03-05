#### Dependencies
* HttpServlet version 2.5
* [GSON](http://code.google.com/p/google-gson/)

##### Using smservlet from precompiled binary JAR library
Latest version:  
[smservlet-1.1.jar](https://s3-eu-west-1.amazonaws.com/smservlet/smservlet-1.1.jar)  

Older versions:  
[smservlet-1.0-SNAPSHOT.jar](https://s3-eu-west-1.amazonaws.com/smservlet/smservlet-1.0-SNAPSHOT.jar)

Start using smservlet by simply adding this library to the build path.

##### Using smservlet from source code 
The repository on github contains a maven2 project. To get this project, open the console and run the following:

1. `git clone https://github.com/mara-mfa/smservlet.git`
2. `mvn clean`
3. `mvn install`

If all dependencies were met, the library should be in the target directory.

##### Importing project into eclipse
If you want to import the project into eclipse, run the following command

4. `mvn -npr eclipse:eclipse` 

This should create files needed for eclipse to recognise the directory as a project. 

Once in eclipse, if there is a problem with building this project (missing dependencies which contain M2_REPO), you have to tell eclipse where is the maven repository. In eclipse, do 

_Project > Properties > Java > Build Path > System Variables_

There, set `M2_REPO` to your maven repository location. (`C:\Users\[user]\.m2\repository` in Windows).

##### Quick start
1. Create Dynamic Web Project
2. Reference either library (precompiled) or project (source code)
3. Reference gson
4. Create servlet which extends com.dvwsolutions.smservlet.SelfMappedServlet
5. Modify web.xml to map requests to the servlet. Use /data/* for mapping all requests starting with data, for example.
6. In the servlet, remove doGet and doPost methods. These are implemented by selfMappedServlet.
7. Create public method and annotate it by data/test for example. In thismethod, return "Hello World" for example.
8. Deploy, test
