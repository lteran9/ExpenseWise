---
name: create-usecase
description: Scaffold a CQRS use case vertical slice with Request, Response, Handler, and FluentValidation validator.
---

# Create a Use Case

Scaffold a complete CQRS use case vertical slice using the name and requirements provided by the user.

1. **Handler and models in `src/Application/UseCases/<UseCaseName>.cs`:**
   - Create `<UseCaseName>` inheriting from `BaseRequestHandler<<UseCaseName>Request, <UseCaseName>Response>`.
   - Inject required repository ports from `Application.UseCases.Ports`.
   - Instantiate or inject `<UseCaseName>RequestValidator`.
   - Create `<UseCaseName>Request` implementing `IRequest<ResponseWrapper<<UseCaseName>Response>>`.
   - Create `<UseCaseName>Response`.
   - Use `Successful(...)`, `Invalid(...)`, or `Failed(...)` methods from `BaseRequestHandler`.
2. **Validator in `src/Application/UseCases/FluentValidation/<UseCaseName>RequestValidator.cs`:**
   - Inherit from `AbstractValidator<<UseCaseName>Request>`.
   - Add applicable validation rules for required fields, lengths, or numeric ranges.
3. Verify compilation by running `dotnet build ExpenseWise.sln`.
