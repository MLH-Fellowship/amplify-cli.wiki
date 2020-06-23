# Page Scope

As fellows learn more about writing tests for the `amplify-cli` project, this wiki page is a great place to document that knowledge. In the future, this wiki page may be broken up into multiple, more specific pages, but for now, it serves as a home for the following information:

- [Mocks](#mocks)
    - [Mocking functions](#mocking-functions)
    - Mocking input or parameters
    - Mocking an entire section of an application's behavior
- Spying
    - Spying on function calls
- Dependency Injection
    - What is it?
    - How does it make testing easier?

## Discussing Implementation Details

When talking about implementation details, it's important to keep the discussion about concepts that are specific to the way that things are done in the `amplify-cli` project. Authors and contributors of this wiki page should be careful not to spend too much time covering concepts that other documentation sources already discuss. For instance, providing an example code snippet that demonstrates _why_ a function call may be mocked in a specific test case may be helpful and relevant, but talking about _how_ to mock a function call with Jest should not be written about.

# Mocks

Mocks are a type of element that appear in unit tests or integration tests. Mocks simulate one of the different possible behaviors of the thing that they are mocking. They come in handy when testing a situation where a specific chain of events occurs, and some of those events are either not the scope of the current test, or are covered by other tests in a project.

## Mocking Functions

Imagine you're writing tests for a piece of code which, among other things, calls a function. Let's say that function returns a `Promise`. You'd like for your tests to exercise your piece of code's functionality when that promise resolves and when it's rejected. In this situation, the tests that you're currently writing aren't responsible for testing the correctness of that function; the tests that you're writing are only concerned with what happens when the promise that that function returns either resolves or rejects. Mocking this function will help us here.

When creating a mock function in a test, we control what that function returns, or what the outcome of that function being called is. A mock function's return value is often hard-coded. This way, things are kept simple, and the mock function doesn't pull focus away from the actual tests.