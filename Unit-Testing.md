## Best Practices for TestNG Unit Testing
| Best Practice                        | Explanation                                 |
| ------------------------------------ | ------------------------------------------- |
| Keep tests small                     | Each test should check ONE behaviour        |
| Use clear naming                     | e.g., `shouldReturnStudent_WhenIdIsValid()` |
| Mock dependencies                    | Use Mockito to isolate the class under test |
| Avoid unnecessary Spring context     | Use simple unit tests when no beans needed  |
| Use DataProviders for repeated logic | Avoid copy-pasting multiple test cases      |
