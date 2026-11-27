# sa-restapi-springboot
Family Cash Card application — a modern way for parents to manage allowance funds for their kids.

## Technologies
- Spring MVC/Spring Web to build Web application.
- Spring Data to connect databases and map relational data to Java objects.
- Spring Security to develop software with a Security First approach.
- JSON: JavaScript Object Notation is used as data interchange format for Family Cash Card API

## Test-Driven Development
- TDD/Test-First approach to development: writing tests before the implementation, then adding implementation in order to make your tests pass.
- TDD: Test Driven Development allows to write tests before implementing the application code. Why apply TDD? By asserting expected behavior before implementing the desired functionality, we’re designing the system based on what we want it to do, rather than what the system already does. Another benefit of “test-driving” the application code is that the tests guide you to write the minimum code needed to satisfy the implementation. When the tests pass, you have a working implementation (the application code), and a guard against introducing errors in the future (the tests).
- TDD cycle. This is called the Red, Green, Refactor development loop:
  Red: Write a failing test for the desired functionality.
  Green: Implement the simplest thing that can work to make the test pass.
  Refactor: Look for opportunities to simplify, reduce duplication, or otherwise improve the code without changing any behavior—to refactor.
  Repeat!

## API Contract
A formal agreement between a software provider and a consumer that abstractly communicates how to interact with each other. This contract defines how API providers and consumers interact, what data exchanges looks like, and how to communicate success and failure cases.

Example:
Request:
URI: /cashcards/{id}
HTTP Verb: GET
Body: None

Response:
HTTP Status:
200 OK if the authenticated card owner retrieves a Cash Card they own
401 UNAUTHORIZED if credentials are missing or invalid
403 FORBIDDEN if the authenticated user does not have the card-owner role
404 NOT FOUND if the Cash Card does not exist or is owned by someone else
Response Body Type: JSON
Example Response Body:
{
"id": 99,
"amount": 123.45,
"owner": "sarah1"
}

Why Are API Contracts Important? 
API contracts are important because they communicate the behavior of a REST API. They provide specific details about the data being serialized (or deserialized) for each command and parameter being exchanged.

## Commit details of: SPGCS-99999: add CashCard model, json serialization and deserialization tests
- `src/main/java/example/cashcard/CashCard.java`
  - Added the `CashCard` record with `id` and `amount` fields.
- `src/test/java/example/cashcard/CashCardJsonTest.java`
  - Added JSON serialization and deserialization tests using `@JsonTest` and `JacksonTester`. 
  - The `@JsonTest` annotation marks the CashCardJsonTest as a test class which uses the Jackson framework (which is included as part of Spring). This provides extensive JSON testing and parsing support. It also establishes all the related behavior to test JSON objects.
  - Autowired `JacksonTester` as it is a convenience wrapper to the Jackson JSON parsing library. It handles serialization and deserialization of JSON objects.
  - Imported AssertJ's `assertThat` to write fluent assertions that verify the serialized and deserialized JSON.
- `src/test/resources/example/cashcard/single.json`
  - Added the expected JSON fixture used by the serialization test.
- `pom.xml`
  - Added `spring-boot-starter-jackson` to provide Jackson support.

## Commit details of: SPGCS-99999: add CashCard Controller, and GET endpoint tests in test class
- `src/main/java/example/cashcard/CashCardController.java`
  - Added `GET /cashcards/{requestedId}`. It returns the Cash Card with ID `99`, or `404 Not Found` for an unknown ID.
- `src/test/java/example/cashcard/CashCardApplicationTests.java`
  - Added tests for the `GET /cashcards/{requestedId}` endpoint's JSON response and not-found behavior.
  - @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT) starts the application on a random port and and make it available for our test to perform requests to it.
  - @AutoConfigureTestRestTemplate: As of Spring Boot 4, `TestRestTemplate` is no longer registered automatically by `@SpringBootTest`, so we add this annotation to have one injected. Its underlying `RestTemplateBuilder` support is provided by the `spring-boot-starter-restclient` test dependency in `pom.xml`.
  - `TestRestTemplate` is used to make HTTP requests.
- `pom.xml`
  - Added `spring-boot-starter-webmvc` for the MVC application and `spring-boot-starter-webmvc-test` for MVC testing.
  - Replaced `spring-boot-starter` and `spring-boot-starter-jackson` with `spring-boot-starter-webmvc`, which includes both transitively.
  - Replaced `spring-boot-starter-test` with `spring-boot-starter-webmvc-test`. It brings in the standard test libraries and MVC testing support, including `spring-boot-resttestclient`, which provides `@AutoConfigureTestRestTemplate` and `TestRestTemplate`.
  - Added `spring-boot-starter-restclient` in test scope because `TestRestTemplate` autoconfiguration also requires `RestTemplateBuilder`, provided by this starter.

## Commit details of: SPGCS-99999: add H2 for Cash Card storage and Spring Data JDBC for database access
- `pom.xml`
  - Added `h2` as the runtime database and `spring-boot-starter-data-jdbc` for Spring Data JDBC repository support.
- `src/main/resources/schema.sql`
  - Created the `cash_card` table with an identity primary key and required amount column.
- `src/test/resources/data.sql`
  - Added a sample Cash Card row (ID `99`, amount `123.45`) for tests.
- `src/main/java/example/cashcard/CashCardRepository.java`
  - Extended `CrudRepository<CashCard, Long>` to provide database-backed lookup operations.
- `src/main/java/example/cashcard/CashCard.java`
  - Marked the `id` record component with Spring Data's `@Id` so it maps to the database primary key.
- `src/main/java/example/cashcard/CashCardController.java`
  - Replaced the hard-coded Cash Card response with a repository lookup; returns `404 Not Found` when the requested ID is absent.

## Commit details of: SPGCS-99999: add CashCard creation POST endpoint and POST test
- `src/main/java/example/cashcard/CashCardController.java`
  - Added `POST /cashcards` to save a Cash Card using the repository.
  - Returns `201 Created` with a `Location` header pointing to the newly created Cash Card.
- `src/test/java/example/cashcard/CashCardApplicationTests.java`
  - Added a POST test that creates a Cash Card, follows the returned `Location`, and verifies the saved card's ID and amount.

## Commit details of: SPGCS-99999: add paginated & sorted Cash Card listing GET endpoint and its tests
- `src/main/java/example/cashcard/CashCardController.java`
  - Added `GET /cashcards` with page and size parameters, optional sorting, and ascending amount as the default sort.
  - Returns the content of the requested page as a JSON list.
- `src/main/java/example/cashcard/CashCardRepository.java`
  - Added `PagingAndSortingRepository` to support paginated and sorted lookups.
- `src/test/resources/data.sql`
  - Added sample Cash Cards with IDs `99`, `100`, and `101` to verify list, paging, and sorting behavior.
- `src/test/java/example/cashcard/CashCardApplicationTests.java`
  - Added HTTP tests for listing Cash Cards, limiting results by page size, sorting by amount, and default pagination and sorting.
- `src/test/java/example/cashcard/CashCardJsonTest.java`
  - Added JSON serialization and deserialization coverage for arrays of Cash Cards.
- `src/test/resources/example/cashcard/list.json`
  - Added the expected JSON array fixture for Cash Card list serialization.
- `src/test/resources/example/cashcard/single.json`
  - Renamed expected.json file to single.json for the single Cash Card serialization fixture for clarity.

## Commit details of: add an in-memory user service for authentication and role-based access control for authorization
- `src/main/java/example/cashcard/CashCard.java`
  - Added `owner` to the Cash Card model so ownership is included in API JSON.
- `src/main/resources/schema.sql` and `src/test/resources/data.sql`
  - Added the required `OWNER` column and populated test Cash Cards for multiple owners.
- `src/test/resources/example/cashcard/single.json` and `list.json`
  - Updated the JSON fixtures to include each Cash Card's owner.
- `pom.xml`
  - Added `spring-boot-starter-security`.
- `src/main/java/example/cashcard/SecurityConfig.java`
  - Defined the security filter chain, HTTP Basic authentication, and a role requirement for `/cashcards/**`.
  - Configured in-memory users through `UserDetailsService` and BCrypt password encoding; the `CARD-OWNER` role is stored as the `ROLE_CARD-OWNER` authority.
- `src/test/java/example/cashcard/CashCardApplicationTests.java`
  - Authenticated requests as Sarah and verified invalid credentials return `401`, a user without the card-owner role receives `403`, and another owner's card is not found (`404`).
- `src/test/java/example/cashcard/CashCardJsonTest.java`
  - Updated JSON serialization and deserialization assertions for the owner field.
- `src/main/java/example/cashcard/CashCardRepository.java` and `CashCardController.java`
  - Added owner-filtered repository queries and used the authenticated username for single-card and paginated list reads, preventing users from retrieving another owner's cards through these endpoints.

#### Authentication and ownership
All HTTP requests to `cashcards/**` endpoints are required to be authenticated using HTTP Basic Authentication security (username and password) and authorized with `CARD-OWNER` role to access the endpoints. Also, do not require CSRF security.

There are many ways of providing user authentication and authorization information for a Spring Boot application using Spring Security. 
For our tests, we'll configure a test-only service that Spring Security will use for this purpose: An InMemoryUserDetailsManager.
Similar to how we configured an in-memory database using H2 for testing the test data, we'll configure an in-memory service with test-users to test Spring Security.

- For `GET /cashcards/{id}`, `GET /cashcards`, and `PUT /cashcards/{id}`, the controller uses the authenticated username as the owner filter. A card owned by another user is treated as not found and returns `404 Not Found`; it is not included in the list response.

Spring Security supports several ways to provide authentication and authorization information. This application uses `InMemoryUserDetailsManager` as a simple test service: it supplies the users and roles Spring Security needs without requiring a separate identity provider or storing user accounts in the Cash Card database. This is similar to using the H2 in-memory database to exercise Spring Data persistence in tests — The in-memory setup makes the integration easy to run, but is not intended as production user management.

Spring Security also supports different authorization models. This application uses role-based access control (RBAC): users have assigned roles, and the role determines whether they may access a feature. A production user service could authenticate many users, but only users assigned the `CARD-OWNER` role should access Family Cash Cards. The role grants access to the endpoints; the owner-scoped queries then ensure a card owner can only retrieve their own cards.

`SecurityConfig` connects Spring Security's request filtering, authentication, and authorization:
- The `SecurityFilterChain` bean builds the rules applied to incoming HTTP requests. `.authorizeHttpRequests(...)` applies the rule to `/cashcards/**`, which covers the collection endpoint and individual-card endpoints. `.httpBasic(...)` turns on HTTP Basic authentication. `httpSecurity.build()` creates the filter chain Spring uses to enforce those rules before a request reaches a controller.
- When a request arrives, Spring reads the Basic credentials and asks the configured `UserDetailsService` for that username. The `InMemoryUserDetailsManager` provides Sarah and Hank's user records from application memory; it does not read or write these accounts in the Cash Card database.
- Spring compares the submitted password with the stored encoded password using the `PasswordEncoder` bean. This configuration uses `BCryptPasswordEncoder`; `.encode(...)` hashes each configured password when building the user records. BCrypt is a one-way password hash, not reversible encryption.
- After successful authentication, Spring checks the user's authorities against `.hasRole("CARD-OWNER")`. Spring's `User` builder `.roles("CARD-OWNER")` creates the authority `ROLE_CARD-OWNER`; `hasRole` automatically looks for that `ROLE_`-prefixed authority. Hank has `ROLE_NON-OWNER` instead, so he can authenticate but does not have permission to use these endpoints.
- If authentication fails (for example, an unknown username or wrong password), the request receives `401 Unauthorized`. If authentication succeeds but the role check fails, it receives `403 Forbidden`. Only a request passing both checks proceeds to the controller.

The role check controls access to the endpoints; it does not by itself decide which user's records are returned or changed. The GET and PUT handlers separately receive the authenticated `Principal` and pass `principal.getName()` to an owner-filtered repository lookup. This is why Sarah cannot retrieve or update Kumar's card even though it exists. An unknown card and a card owned by someone else both return `404 Not Found`, avoiding disclosure that another user's card exists. The POST handler currently checks the role but saves the `owner` value from the submitted request body; it does not yet enforce that the new card's owner matches the authenticated username.

CSRF protection is disabled in this configuration so the API's POST test/client can submit a request without a CSRF token. This is a deliberate setup for this API example, not a general recommendation for browser-based applications that use cookies or sessions. HTTP Basic credentials are Base64-encoded, not encrypted, so use HTTPS in any deployed environment to protect them in transit.

The current in-memory accounts are for development and tests only:

| Username | Password | Role | Test data |
|---|---|---|---|
| `sarah1` | `abc123` | `CARD-OWNER` | Owns Cash Cards `99`, `100`, and `101` |
| `hank-owns-no-cards` | `qrs456` | `NON-OWNER` | Has no card-owner access |

For example, Sarah can authenticate to read one of her cards with:

```sh
curl -u sarah1:abc123 http://localhost:8080/cashcards/99
```

`POST /cashcards` also requires the `CARD-OWNER` role. It currently persists the `owner` supplied in the request body; the controller does not yet replace or validate that value against the authenticated username. The in-memory accounts and passwords are not suitable for production; use an appropriate user-management solution and externally managed credentials before deployment.

## Commit details of: SPGCS-99999: add PUT endpoint and its tests
- `src/main/java/example/cashcard/CashCardController.java`
  - Added `PUT /cashcards/{requestedId}` to update the amount of an existing Cash Card.
  - Looks up the card using both its ID and the authenticated username. If found, saves the new amount while retaining the original ID and setting the owner from the authenticated principal, then returns `204 No Content`.
  - Returns `404 Not Found` when the ID does not exist or the card belongs to another user.
- `src/test/java/example/cashcard/CashCardApplicationTests.java`
  - Added tests for a successful update, an unknown ID, and an attempt to update another user's Cash Card.
- why are we using `TestRestTemplate.exchange()`? Because there is no `TestRestTemplate.put()` method.
- The exchange() method is a more general version of the xyzForEntity() methods we've used in other tests: exchange() requires the verb and the request entity (the body of the request) to be supplied as parameters.  Using getForEntity() as an example, you can imagine that the following two lines of code accomplish the same goal:
`.exchange("/cashcards/99", HttpMethod.GET, new HttpEntity(null), String.class);`
The above line is functionally equivalent to the following line:
`.getForEntity("/cashcards/99", String.class);`

## Commit details of: SPGCS-99999: add DELETE endpoint and its tests
- `src/main/java/example/cashcard/CashCardController.java`
  - Added `DELETE /cashcards/{requestedId}` to delete an existing Cash Card.
  - Looks up the card using both its ID and the authenticated username. If found, deletes the card and returns `204 No Content`.
  - Returns `404 Not Found` when the ID does not exist or the card belongs to another user.
- `src/test/java/example/cashcard/CashCardApplicationTests.java`
  - Added tests for a successful deletion, an unknown ID, and an attempt to delete another user's Cash Card.
- We have a `TestRestTemplate.delete()` convenience method we could use, but it returns Void. For a DELETE operation, we need to return a status code of `204 No Content`, so we have again chosen the generic TestRestTemplate.exchange() method which can return a ResponseEntity with status code.