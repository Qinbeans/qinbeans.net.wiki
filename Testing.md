# How do I test?

`./test` checks all tests.

## Frontend

I typically test using the `bun wiptest` command.  Testing usually consists of functions that don't require the backend to function.

## Backend

With the backend, I can get coverage using go tools.  I aimed to achieve about 80%+ coverage for most modules.  I test almost all endpoints and helper functions in order to check their functionality.