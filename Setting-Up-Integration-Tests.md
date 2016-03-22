### Summary of Problem
I wanted to see how to create an integration test for the API I am building. Along the way to standing up the first test, I have learned a few things...

## Setting Up a Test DB
In order to test the API in isolation of the database I use for development/debugging, I needed to have a dedicated database  with which to run tests against.

This involved a few steps:

1. Creating a copy of the DB on my local host
2. Filling it will some initial data
3. Adding an App.config file to my integration test project
