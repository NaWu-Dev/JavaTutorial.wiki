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
<build>
  <plugins>
	<plugin>
	   <groupId>org.apache.maven.plugins</groupId>
	   <artifactId>maven-jar-plugin</artifactId>
	   <configuration>
		 <archive>
		   <manifest>
		     <addClasspath>true</addClasspath>
		     <classpathPrefix>lib/</classpathPrefix>
		     <!-- package -->
		     <mainClass>com.nana.edu.Application.**MainClass**</mainClass>
	       </manifest>
		 </archive>
	   </configuration>
	</plugin>
	<plugin>
	  <groupId>org.apache.maven.plugins</groupId>
	  <artifactId>maven-dependency-plugin</artifactId>
	  <executions>
	    <execution>
		   <id>copy-dependencies</id>
		   <phase>prepare-package</phase>
		   <goals>
			  <goal>copy-dependencies</goal>
		   </goals>
		   <configuration>
			 <outputDirectory>${project.build.directory}/lib</outputDirectory>
			 <overWriteReleases>false</overWriteReleases>
			 <overWriteSnapshots>false</overWriteSnapshots>
			 <overWriteIfNewer>true</overWriteIfNewer>
		   </configuration>
	    </execution>
	  </executions>
	</plugin>
  </plugins>
</build>

***

### Problem: Failed to convert from type [java.lang.String] to type [java.util.Date]

Solution: Add @DateTimeFormat() in class. Reference: https://stackoverflow.com/questions/24698524/spring-mvc-with-jpa-databinding

***

### Swagger for Spring boot project

http://appsdeveloperblog.com/add-swagger-to-spring-boot-project/
https://www.baeldung.com/swagger-2-documentation-for-spring-rest-api
https://hantsy.gitbooks.io/build-a-restful-app-with-spring-mvc-and-angularjs/content/swagger.html

