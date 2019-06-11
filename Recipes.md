This section describes available test recipes, their configuration parameters and metrics reported.
See [Use cases](https://github.com/Netflix/probnik/wiki/Use-cases) for applications of these recipes.

## http_get
Performs a series (pulses) of downloads on a given set of URLs, using HTTP GET request. Measures total download time, as well as subcomponents of the request: DNS, TCP, TLS, Time To First Byte.

### Recipe parameters
* `targets: [{name: <string>, target: <string>}]` - specifies a list of URLs to download data from. `name` is a unique (within a recipe) identifier of the target, `target` contains full URL path.
* `name: <string>` - recipe name. Used to separate several configuration of the same recipe.
* `type: <string>` - recipe type, always `http_get` for this recipe.
* `pulses: <number>` - specifies number of consequent requests to make for each target in the list. Used to measure request time for both first request (requiring to establish a new connection) and request on already established connection (or estimate whether connections are being reused).
* `pulse_delay: <number>` - interval (in ms) between pulses. Delay is measured from the end time of the last pulse.
* `pulse_timeout: <number>` - timeout (in ms) for each pulse request.
* `next: <number>` - delay (in ms) to repeat a probe recipe run after completion. Set to 0 to disable.
* `ctx: [{<key>: <value>}]` - an object to pass additional context to a recipe result. E.g. client ip, timestamp when recipe was generated.

### Recipe report
* `name: <string>` - recipe name.
* `type: <string>` - recipe type, always `http_get` for this recipe.
* `ctx: [{<key>: <value>}]` - an object with additional context about this recipe run (see the `ctx` in the probe recipe above).
* `data: [<ProbePulseReport>]` - list of results for each probe target. See description of `ProbePulseReport` attributes below.

`ProbePulseReport` attributes:
* `name: <string>` - target name
* `target: <string>` - full URL path to a target being measured
* `data: [<ProbePulseSampleReport>]` - array of results for each pulse. See description `ProbePulseSampleReport` attributes below.


`ProbePulseSampleReport` attributes:
* `start: <number>` - timestamp of a start time of the pulse.
* `d: <number>` - total duration (in ms) of the pulse.
* `sc: <number>` - status code of the pulse result. HTTP code in case of a success, `0` in case of a failed request.
* `size: <number>` - total payload size (in bytes).
* `ttfb: <number>` - time to first byte (in ms).
* `dns: <number>` - time to get DNS response for a hostname being used. 0 if hostname was cached.
* `tcp: <number>` - time to establish a TCP connection. 
* `tls: <number>` - time to establish a TLS connection (if https is being used in a target path).
* `via: <string>` - via header for the HTTP request.