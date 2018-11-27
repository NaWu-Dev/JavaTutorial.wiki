<h3>Problem: java spring mvc Error：No mapping found for HTTP request with URI</h3>

Solution 1: Remove any files sitting in WebContent that would be considered default pages (eg, index.html, index.jsp, default.html, etc). 

Solution 2: Rebuild project. @_@

***

### Problem: [http://java.sun.com/jsp/jstl/core] cannot be resolved in either web.xml or the jar files deployed with this application

Solution: Change the <web-app> version in web.xml minor 4.0. Eg, 3.9. 

***

### Problem: Could not obtain transaction-synchronized Session for current thread

Solution: Missing @Transactional

***

### Problem: java.lang.ClassNotFoundException: org.apache.jsp.WEB_002dINF.view. 

Solution 1: Check jsp VERY carefully. @_@

Solution 2: If jsp contains @taglib, reinclude *jstl* jar.

***

### Problem: Could not write JSON: Infinite recursion (StackOverflowError); nested exception is com.fasterxml.jackson.databind.JsonMappingException: Infinite recursion (StackOverflowError)

Solution: Use two annotations to solve the infinite recursion problem without ignoring the getters/setters during serialization: @JsonManagedReference and @JsonBackReference.
https://stackoverflow.com/questions/3325387/infinite-recursion-with-jackson-json-and-hibernate-jpa-issue

***

### Problem: Map java.util.Date to DB column. 

Solution: Map with @Temporal annotation. Eg, @Temporal(TemporalType.DATE)
https://thoughts-on-java.org/hibernate-tips-map-java-util-date-database-column/

***

### Problem: Intellij throws error "Could not Autowire. No beans of...". 

Solution: Add a @Bean method to your @SpringBootApplication class. For example, 
> @SpringBootApplication
> public class FlightcheckinApplication {

>     public static void main(String[] args) {
>         SpringApplication.run(FlightcheckinApplication.class, args);
>     }

>     @Bean
>     public ReservationRestClientImpl reservationRestClient() {
>         return new ReservationRestClientImpl(); 
>     }
> }

***

### Problem: Spring boot JAR is too big. 

Solution: Exclusion dependency jar into lib folder by modifying pom.xml. Eg,
_<build>_
  _<plugins>_
	_<plugin>_
	   _<groupId>org.apache.maven.plugins</groupId>_
	   _<artifactId>maven-jar-plugin</artifactId>_
	   _<configuration>_
		 _<archive>_
		   _<manifest>_
		     _<addClasspath>true</addClasspath>_
		     _<classpathPrefix>lib/</classpathPrefix>_
                     _<!-- package -->_
		     _<mainClass>com.nana.test.application</mainClass>_
	       _</manifest>_
		 _</archive>_
	   _</configuration>_
	_</plugin>_
	_<plugin>_
         _<!-- This plugin will copy dependencies jar into target/lib folder -->_
	  _<groupId>org.apache.maven.plugins</groupId>_
	  _<artifactId>maven-dependency-plugin</artifactId>_
	  _<executions>_
	    _<execution>_
		   _<id>copy-dependencies</id>_
		   _<phase>prepare-package</phase>_
		   _<goals>_
			  _<goal>copy-dependencies</goal>_
		   _</goals>_
		   _<configuration>_
			 _<outputDirectory>${project.build.directory}/lib</outputDirectory>_
			 _<overWriteReleases>false</overWriteReleases>_
			 _<overWriteSnapshots>false</overWriteSnapshots>_
			 _<overWriteIfNewer>true</overWriteIfNewer>_
		   _</configuration>_
	    _</execution>_
	  _</executions>_
	_</plugin>_
  _</plugins>_
_</build>_