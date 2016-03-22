### Summary of Problem
I wanted to see how to create an integration test for the API I am building. Along the way to standing up the first test, I have learned a few things...

## Setting Up a Test DB
In order to test the API in isolation of the database I use for development/debugging, I needed to have a dedicated database  with which to run tests against.

This involved a few steps:

1. Creating a copy of the DB on my local host
2. Filling it will some initial data
3. Adding an App.config file to my integration test project

## Modifying The Way I Added HTTP Response Headers
In the process of running my first test, I noticed that the method below threw an exception stating "This operation requires IIS integrated pipeline mode"
    
    HttpContext.Current.Response.Headers.Add("X-Pagination",
                        Newtonsoft.Json.JsonConvert.SerializeObject(paginationHeader));

...which led me to [this](http://stackoverflow.com/questions/22313167/this-operation-requires-iis-integrated-pipeline-mode) SO question.

## Establishing an HTTP Server and Client

## Updating The Way I Configure My Controller Routes

## Faking an HTTP Context
