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
- `src/test/resources/example/cashcard/expected.json`
  - Added the expected JSON fixture used by the serialization test.
- `pom.xml`
  - Added `spring-boot-starter-jackson` to provide Jackson support.