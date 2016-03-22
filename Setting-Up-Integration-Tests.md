## Summary of Problem
I wanted to see how to create an integration test for the API I am building. Along the way to standing up the first test, I have learned a few things...

### Setting Up a Test DB
In order to test the API in isolation of the database I use for development/debugging, I needed to have a dedicated database  with which to run tests against.

This involved a few steps:

1. Creating a copy of the DB on my local host
2. Filling it will some initial data
3. Adding an App.config file to my integration test project

### Modifying The Way I Added HTTP Response Headers
In the process of running my first test, I noticed that the method below threw an exception stating "This operation requires IIS integrated pipeline mode"
    
    HttpContext.Current.Response.Headers.Add("X-Pagination",
                        Newtonsoft.Json.JsonConvert.SerializeObject(paginationHeader));

...which led me to [this](http://stackoverflow.com/questions/22313167/this-operation-requires-iis-integrated-pipeline-mode) SO question.

### Establishing an HTTP Server and Client
In order to run the tests, I needed to create an instance of an HTTP Server (System.Web.Http) and HTTP Client (System.Net.Http), which I did with the following code:

    var config = new HttpConfiguration();
            config.Routes.AddHttpRoutes();
            config.IncludeErrorDetailPolicy = IncludeErrorDetailPolicy.Always;

            var server = new HttpServer(config);
            _client = new HttpClient(server);

which brings me to the next lesson learned...

### Updating The Way I Configure My Controller Routes
In order to run the code above, I needed to modify the way routes within the WebApiConfig.cs class were configured, which I did following [this](https://blogs.endjin.com/2013/01/integration-testing-with-web-api/) blog post.

### Faking an HTTP Context
Lastly, I needed to actually create a fake HTTP Context (System.Web), following the direction of [this](http://blog.developers.ba/fake-session-object-httpcontext-integration-tests/) blog.

### Where to Go From Here?
Everything I have written up to the point of creating this Wiki Page has been to simply "stand up" an integration test. There are a few things I'd like to do in order to call this a bigger success:

1. Create an HttpClient and HttpServer once per test class (so that it's not running on every test)
2. Find a way to "tear" down, or reset my test database to a consistent state before running each test

Once I have all of this complete, I will move on to writing out more integration tests so that I do not have to continuously debug the application through Chrome/Postman to confirm my controllers are operating as expected!
