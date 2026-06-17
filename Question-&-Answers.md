# # Backend Libraries

Q1: What is Spring Boot and why do we use it in InterviewIQ?
Spring Boot is a framework that makes building Java REST APIs fast by auto-configuring everything. We use it as the backbone of our backend — it manages all layers from controller to database.

Q2: What is Spring Data JPA and what does it do?
It connects our Java code to the PostgreSQL database. Instead of writing raw SQL, we just define repository interfaces like UserRepository and Spring generates the queries automatically.

Q3: What is Spring Security and what role does it play?
It handles all authentication and authorization. In InterviewIQ it protects endpoints, manages BCrypt password encoding, and validates JWT tokens on every incoming request.

Q4: What is Flyway and why is it important?
Flyway is a database migration tool. It runs SQL scripts (like V1__create_users_table.sql) automatically when the app starts, keeping the database schema in sync with the code across all environments.

Q5: What is Lombok and how does it help?
Lombok generates boilerplate code like getters, setters, and constructors at compile time using annotations. @Data on the User entity replaces hundreds of lines of repetitive code.

Q6: What is the JJWT library used for?
JJWT (Java JWT) is used to generate and verify JWT tokens. In JwtService.java we use Jwts.builder() to create tokens and Jwts.parser() to validate them.

Q7: What is the PostgreSQL JDBC driver?
It is the connector between Java and PostgreSQL. Without it, HikariCP cannot open a connection to the database. It is added as a runtime dependency since we never reference it directly in code.

Q8: What is HikariCP?
It is a connection pool that manages database connections efficiently. Instead of opening a new connection for every request, it reuses existing ones. Spring Boot includes it by default.

Q9: What is the Bean Validation library used for?
It provides annotations like @NotBlank, @Email, @Size, and @Pattern that validate incoming request data automatically before the controller method runs.

Q10: What is Mockito used for in testing?
Mockito creates fake (mock) versions of dependencies in unit tests. We used it to mock UserRepository and PasswordEncoder in AuthControllerTest so no real database is needed.

Q11: what is @Transactional in a service class?
@Transactional in a Spring service class automatically wraps database operations inside a single database transaction. It ensures data integrity by following the "all-or-nothing" rule.
How It Works----Automatic Commit: Saves all database changes if the method finishes successfully.Automatic Rollback: Undoes all database changes if the method throws a runtime exception.Proxy Pattern: Spring creates a proxy wrapper around your service bean to manage begin, commit, and rollback commands.

Q12: why is @AuthenticationPrincipal used in a controller?
@AuthenticationPrincipal resolves the currently logged-in user directly into a Spring MVC controller method parameter. It eliminates the need to manually fetch the user from the security context.
Why Use It?---Reduces Boilerplate: Replaces multiple lines of security lookup code with a single annotation.Direct Access: Injects your custom user details object (e.g., UserDetails or a custom domain user) immediately.Type Safety: Automatically casts the principal to your specified class type.Testability: Makes controllers easier to unit test by allowing you to pass a mock user object into the method.

Q13: what is @manyto one fetch = fetchtype.lazy and what are all the different fetchtypes?
The @ManyToOne(fetch = FetchType.LAZY) annotation tells your application to fetch a parent entity from the database only when you specifically request it. This saves memory and speeds up initial queries because it avoids unnecessary data joining.
The standard JPA/Hibernate framework features two main FetchType options to control how related data is loaded.
a) FetchType.LAZY: 
How it works: Loads the primary entity first without retrieving the related object. It replaces the related object with a "proxy" and fires a background SELECT statement only when you first call the getter method for that relationship.When to use: Recommended by experts for almost all relationships to avoid performance bottlenecks.Watch out for: If your database session closes before you access the lazy-loaded property, you will encounter a LazyInitializationException. 
b) FetchType.EAGER
How it works: Immediately pulls all associated relationships in the same initial query using an SQL JOIN.Default behavior: All to-one associations (like @ManyToOne and @OneToOne) are EAGER by default in the standard JPA specification.Watch out for: It acts as a major performance risk. If you load a list of entities, and each is linked to 5 other EAGER entities, it can trigger hundreds of unneeded queries and degrade application performance.

# # Backend Dependeencies and how they're used in the code 
1. Lombok
Dependency: 
                <dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
Usage:
import lombok.Data;
import lombok.AllArgsConstructor;
import lombok.NoArgsConstructor;
What it does: Removes boilerplate code. Without Lombok, you would write hundreds of lines of getters and setters manually.
# # Frontend Libraries
Q1: Do research on whether to use .js or .jsx extensions in frontend.(what is the standard industry procedure?)
Usually we use .js and .jsx extensions just to let the compiler know that a file has jsx html in it, or we can simply understand this by seeing the file icon. But, Bundlers handle JSX in .js by default, but Vite explicitly asks for .jsx — so we follow that. Unlike for tsx and ts we need to explicitly mention the extensions as the compiler does not do by default.