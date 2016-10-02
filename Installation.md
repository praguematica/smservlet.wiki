#### Example Project
I have created a very simple maven project for a quick start
https://github.com/praguematica/smservlet-example

#### Dependencies
* HttpServlet version 2.5
* [GSON](http://code.google.com/p/google-gson/) (in case you want to serialize / deserialize in JSON)

##### Getting smservlet from OSS Sonatype maven repository 
Add the following to your pom.xml file (or maven settings.xml file):
```xml
<project>
...
  <repositories>
    <repository>
      <id>sonatype-nexus-releases</id>
      <url>https://oss.sonatype.org/content/repositories/releases</url>
    </repository>

    <!-- For snapshots use following -->
    <!-- <repository> -->
    <!--   <id>sonatype-nexus-snapshots</id> -->
    <!--   <url>https://oss.sonatype.org/content/repositories/snapshots</url> -->
    <!-- </repository> -->
   
  </repositories>
...
  <dependencies>
    <dependency>
      <groupId>uk.co.praguematica</groupId>
      <artifactId>smservlet</artifactId>
      <version>1.2.0</version>
    </dependency>
    <dependency>
      <groupId>javax.servlet</groupId>
      <artifactId>servlet-api</artifactId>
      <version>2.5</version>
    </dependency>
  </dependencies>
...
</project>
```
##### Using smservlet from source code 
The repository on github contains a maven2 project. To get this project, open the console and run the following:

1. `git clone https://github.com/pragueamatica/smservlet.git`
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
7. Create **public** method and annotate it by data/test for example. In thismethod, return "Hello World" for example.
8. Deploy, test
