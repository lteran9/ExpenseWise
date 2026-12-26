---
name: add-api-endpoint
description: Add an ASP.NET Core Web API endpoint connected to a MediatR use case in src/Presentation/Api.
---

# Add an API Endpoint

Add an API action endpoint for the request provided by the user.

1. Locate the appropriate controller in `src/Presentation/Api/Controllers/`.
2. Follow the standard action structure:
   - Add route and HTTP verb attributes (for example, `[HttpPost(nameof(ActionName))]`).
   - Add OpenAPI metadata: `[ProducesResponseType(typeof(ResponseDto), StatusCodes.Status200OK)]`, `[ProducesResponseType(typeof(object), StatusCodes.Status400BadRequest)]`, and `[ProducesResponseType(typeof(object), StatusCodes.Status500InternalServerError)]`.
   - Send the request to MediatR via `await _mediator.Send(request)`.
   - Return `Ok(response.Result)` when `response.Succeeded` is true; otherwise return `BadRequest(response)`.
   - Wrap execution in a `try/catch` returning `Problem(detail: ex.Message)`.
3. Verify compilation by running `dotnet build ExpenseWise.sln`.
