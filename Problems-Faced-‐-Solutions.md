1. Flyway DB migration - Added Spring-starter-flyway dependency to pom.xml
2. @Autowired for ObjectMapper() in AuthControllerTest.java (Tests were failing) - Removed @Autowired and injected it manually by using 
              private ObjectMapper objectMapper = new ObjectMapper();