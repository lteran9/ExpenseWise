---
name: generate-regression-tests
description: Generate xUnit regression tests for an ExpenseWise use case handler or FluentValidation validator.
---

# Generate Regression Tests

Generate tests for the use case handler or validator identified by the user in `src/Tests/Regression`.

1. Locate or create the test file under:
   - `src/Tests/Regression/UseCases/<UseCaseName>Tests.cs` for MediatR use cases.
   - `src/Tests/Regression/Validators/<ValidatorName>Tests.cs` for FluentValidation validators.
2. Follow repository testing patterns:
   - Use `[Theory]` and `[AutoMoq]`.
   - Use `[Frozen] Mock<IRepository>` parameters when mocking use-case dependencies.
   - Name tests `MethodName_Condition_ExpectedResult`.
   - Structure tests using Arrange, Act, Assert.
   - Pass `CancellationToken.None` when calling `Handle(request, CancellationToken.None)`.
3. Cover successful execution, validation failures, missing entity or null repository results, and applicable boundary or error conditions.
4. Verify the tests by running `dotnet test --no-build`.
