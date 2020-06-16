# Page Scope

As fellows learn more about writing tests for the `amplify-cli` project, this wiki page is a great place to document that knowledge. In the future, this wiki page may be broken up into multiple, more specific pages, but for now, it serves as a home for the following information:

- Mocks
    - Mocking functions
    - Mocking input or parameters
    - Mocking an entire section of an application's behavior
- Spying
    - Spying on function calls
- Dependency Injection
    - What is it?
    - How does it make testing easier?

## Discussing Implementation Details

When talking about implementation details, it's important to keep the discussion about concepts that are specific to the way that things are done in the `amplify-cli` project. Authors and contributors of this wiki page should be careful not to spend too much time covering concepts that other documentation sources already discuss. For instance, providing an example code snippet that demonstrates _why_ a function call may be mocked in a specific test case may be helpful and relevant, but talking about _how_ to mock a function call with Jest should not be written about.