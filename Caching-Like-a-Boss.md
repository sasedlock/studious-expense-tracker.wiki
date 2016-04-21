# What is Caching?
## Mechanism by which to store the state of a resource

# Why is it Useful?
## Reduces the time to load resources
## Mitigates the challenges of trafficking resources

# How Does it Work?
## Uses ETags to identify state of a resource
## In-memory vs persistent storage

# What Configurations are Necessary?
## Depends on how it is implemented

# Test Drive
## Before caching
### Initial response time
Single resource (expense group) - 4,507 ms
### Subsequent response time
Single resource (expense group)
* 2,315 ms
* 1,631 ms
* 2,133 ms
* Average - 2,026 ms
## Initial response time
## Subsequent response time (with no ETag)
## Subsequent response time (with ETag)
## Comparison


# Want to Learn More?
Check out [this](http://bitoftech.net/2014/02/08/asp-net-web-api-resource-caching-etag-cachecow/) blog, or [this](http://www.hanselman.com/blog/NuGetPackageOfTheWeekASPNETWebAPICachingWithCacheCowAndCacheOutput.aspx) one.