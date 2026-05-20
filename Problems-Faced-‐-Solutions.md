1. Flyway DB migration - Added Spring-starter-flyway dependency to pom.xml
2. @Autowired for ObjectMapper() in AuthControllerTest.java (Tests were failing) - Removed @Autowired and injected it manually by using 
              private ObjectMapper objectMapper = new ObjectMapper();
3. FLyway used Drop table and everytime we run the application, does the table gets created everytime?
solution: Flyway uses flyway_Schema_history table which tracks the versions of the sql scripts which were previously ran by flyway and it doesn't rerun  them for every application restart.