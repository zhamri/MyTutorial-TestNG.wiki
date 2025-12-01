## Important Topics
1. What is TestNG
1. Key annotations
1. How to create a test class
1. How to run data-driven testing
1. Parallel testing
1. Assertions
1. Difference TestNG vs JUnit
1. TestNG XML suite structure
1. How to integrate TestNG with Maven
1. How to generate reports

## Purpose of TestNG
TestNG is a testing framework for Java built to cover:
1. Unit Testing
2. Integration Testing
3. Functional Testing
4. Parallel Testing
5. Data-driven Testing
>It is more flexible and powerful than JUnit, especially for larger real-world systems.

## Important TestNG Annotations
| Annotation      | Meaning                               |
| --------------- | ------------------------------------- |
| `@Test`         | Marks a test method                   |
| `@BeforeMethod` | Runs before **each test**             |
| `@AfterMethod`  | Runs after **each test**              |
| `@BeforeClass`  | Runs once before class                |
| `@AfterClass`   | Runs once after class                 |
| `@BeforeSuite`  | Runs before all tests in the suite    |
| `@AfterSuite`   | Runs after all tests in the suite     |
| `@DataProvider` | Supplies data for data-driven testing |
| `@Parameters`   | Inject parameters from XML            |

## Assertions
Most commonly used TestNG assertions:
| Assertion         | Purpose                    |
| ----------------- | -------------------------- |
| `assertEquals()`  | Compare expected vs actual |
| `assertTrue()`    | Must be true               |
| `assertFalse()`   | Must be false              |
| `assertNull()`    | Value must be null         |
| `assertNotNull()` | Value must not be null     |
| `assertThrows()`  | Ensure exception occurs    |

## What TestNG Cannot Do
1. Cannot test frontend like Angular (use Jasmine/Karma or Playwright)
1. Cannot mock automatically (need Mockito)
1. Cannot generate beautiful reports by default (need Allure)