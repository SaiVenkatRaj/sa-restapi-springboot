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
200 OK if the user is authorized and the Cash Card was successfully retrieved
401 UNAUTHORIZED if the user is unauthenticated or unauthorized
404 NOT FOUND if the user is authenticated and authorized but the Cash Card cannot be found
Response Body Type: JSON
Example Response Body:
{
"id": 99,
"amount": 123.45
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

## Commit details of: SPGCS-99999: add paginated & sorted Cash Card listing GET endpoint, and it's tests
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