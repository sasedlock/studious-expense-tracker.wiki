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
* Round 1 - 2,315 ms
* Round 2 - 1,631 ms
* Round 3 - 2,133 ms
* **Average - 2,026 ms**

## After caching
### Initial response time
Single resource (expense group) - 4,604 ms
### Subsequent response time (with no ETag)
Single resource (expense group)
* Round 1 - 1,726 ms
* Round 2 - 1,962 ms
* Round 3 - 2,195 ms
* **Average - 1,961 ms**

### Subsequent response time (with ETag)
Single resource (expense group) 
* Round 1 - 1,011 ms
* Round 2 - 1,417 ms
* Round 3 - 748 ms
* Round 4 - 773 ms
* Round 5 - 655 ms
* **Average - 921 ms**

## Comparison


# Want to Learn More?
Check out [this](http://bitoftech.net/2014/02/08/asp-net-web-api-resource-caching-etag-cachecow/) blog, or [this](http://www.hanselman.com/blog/NuGetPackageOfTheWeekASPNETWebAPICachingWithCacheCowAndCacheOutput.aspx) one.