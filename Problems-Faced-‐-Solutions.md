1. Flyway DB migration - Added Spring-starter-flyway dependency to pom.xml
2. @Autowired for ObjectMapper() in AuthControllerTest.java (Tests were failing) - Removed @Autowired and injected it manually by using 
              private ObjectMapper objectMapper = new ObjectMapper();
3. FLyway used Drop table and everytime we run the application, does the table gets created everytime?
solution: Flyway uses flyway_Schema_history table which tracks the versions of the sql scripts which were previously ran by flyway and it doesn't rerun  them for every application restart.

4. How does java class knows that it should run the application-test.properties?
solution: In a Spring Boot environment, your Java class "knows" to use application-test.properties primarily through Spring Profiles or explicit annotations.
     a. The @ActiveProfiles Annotation: Placing @ActiveProfiles("test") on your test class explicitly tells Spring to load application-test.properties.
     b. Environment Variables: Setting spring.profiles.active=test in your IDE run configuration or as a system property (-Dspring.profiles.active=test).
5. current_role has some issues with postgreSQL and it is not being recognised as a column?
solution: current_role is a reserved keyword in PostgreSQL, causing a syntax error in the Flyway V2 migration script. Renamed the column to job_title to resolve the issue