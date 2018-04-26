Welcome to the SpringCore-Maven wiki!



1. First install maven; I used brew install mvn
2. Run the following commnad to generate intial directory
mvn archetype:generate -DgroupId=SpringCore -DartifactId=SpringExamples 
-DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

*Use this commnd with -X to get details during creation*

3. Now the directory in which you  run this command, mvn  created a maven project folder in which are pom.xml and src;
  Go in to this folder and run mvn clean install.
```
Use following to make chagnes in pom.xml from commnad prompt; Highly recommended that you use a GUI text editor
vi filename
Make chagnes
:q Enter or :q! Depending upon you want to save or don't want to save your output 
Use i to get into writing mode; press esc when you want to stop writing
After that :wq to save and then quit with modification saved to the document
```
4. Add following in pom.xml
```
		<dependency>
      <groupId>org.springframework</groupId> 
      <artifactId>spring-context</artifactId> 
      <version>4.2.6.RELEASE</version>
    </dependency>
    <dependency> 
      <groupId>org.springframework</groupId>
      <artifactId>spring-core</artifactId> 
      <version>4.2.6.RELEASE</version>
    </dependency>
```
5. Do mvn clean install again
6. Create a resources “/src/main/resources” folder and Create an xml file (Spring-Module.xml) at “src/main/resources/Spring-Module.xml as these files won't be created automatically
7. Make necessary changes in your code.
8. Do mvn clean compile to compile to mvn project ( use mvn clean compile -e to see full log in case of error)
9. At last use mvn exec:java -Dexec.mainClass="SpringCore.App"  to run your project.



