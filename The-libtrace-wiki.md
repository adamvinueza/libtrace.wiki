## Welcome

Welcome to the libtrace wiki!

I started this wiki to document how I'm teaching myself the fundamental ideas of observability, chiefly by rewriting (ahem, mostly _transcribing_) [Honeycomb's](https://honeycomb.io) Python events and tracing SDKs.

## How this project came about

My first exposure to observability was back in 2011-2015, while I was working at CoreLogic. I'd written a simple logging library for our services, and over time the library ended up being used to observe our production systems: we put "call identifiers" into every public and most private API methods, so we could trace API calls from initial request to final response, from service to service, often drilling down into core libraries. We logged all kinds of stuff: incoming IP addresses, function names and parameters and return values, error messages and stack traces, memory usage, elapsed times, et cetera et cetera et cetera.

We did this because it was the only way we could understand what our services were doing in production: we discovered that they often behaved very differently there than in our development and test systems. Only production traffic was able to reveal that our indexes were optimized for only certain kinds of queries, or that some queries went to pull data off disk 800 times more often than other queries, or that a single minute-long query could cause other queries to wait 20 minutes, because the server had run out of threads to allocate.

