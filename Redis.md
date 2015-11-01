# Redis

Redis is used to reduce the number of API requests by caching successful requests. 

## Configuration

MuSAPI expects Redis to be available on `localhost:6379`, or the [MOJO_REDIS_URL](https://metacpan.org/pod/Mojo::Redis2#url) environment variable to specify a different host / IP. MusAPI has been tested with Redis 3.0.5, however afaik there's no reason other versions shouldn't work.

## Redis unavailability

If Redis is not installed, or unavailable for whatever reason, error messages will be output on each lookup - however the service will proceed - performing live lookups for each request.