## Use cases
Probnik was built to test different components involved in the client's request path, e.g. testing request latency, DNS resolution times etc. Having said that, the "probing" approach can be extended to other scenarios, like availability monitoring, prototyping or traffic modeling.

Below is a list of currently known use cases, with brief explanation.
### Performance
#### Comparing client HTTP(s) request latencies against several server locations.
* **Objective**: find a server location(s) with lowest time to transfer specific HTTP(s) payload to clients.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on each location being tested. DNS is used to steer each target to a desired server location.
* **Diff**: server location. DNS is used to steer each target to a desired server location.
* **Metric comparison**: report.duration for each target.

#### Comparing client HTTP(s) request latencies for various network paths.
* **Objective**: find a fastest possible network path between your clients and servers.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on current server(s). DNS is used to steer a client to a desired network path.
* **Diff**: network path. E.g. DNS unicast to your server, TCP Anyast, using a transparent proxy, different traffic shaping policy on your routing infrastructure.
* **Metric comparison**: report.duration for each target.

#### DNS provider comparison.
* **Objective**: compare DNS resolution times for different Auth DNS providers.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on your server(s).
* **Diff**: DNS names hosted on Auth DNS providers being compared, all resolving to an IP your HTTP server.
* **Metric comparison**: report.dns for each target.

#### DNS configuration comparison.
* **Objective**: compare latency impact of different DNS configuration.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on your server(s).
* **Diff**: DNS names hosted on your current DNS provider. All names resolve to the IP address of your HTTP server, but differ in DNS A/AAAA/CNAME record config (e.g. TTL duration, delegation sequence, hostname length, usage of provider-specific features etc).
* **Metric comparison**: report.dns for each target.

#### TCP settings comparison.
* **Objective**: compare latency impact of different TCP configurations.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on your server(s). If not being able to control TCP configuration on HTTP hostname, HTTP(s) endpoints deployed on identical server(s), configured with a different TCP stack.
* **Diff**: TCP configuration per target. Unique hostname per target, with DNS being used to steer each target to your  server. Server is configured with a specific TCP parameters (e.g. congestion control, initial congestion window) per hostname.
* **Metric comparison**: report.ttfb, report.duration for each target.

#### TLS ciphers performance analysis.
* **Objective**: compare latency impact of different TLS configurations.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on your server(s). If not being able to control TCP configuration on HTTP hostname, HTTP(s) endpoints deployed on identical server(s), configured with a different TCP stack.
* **Diff**: TCP configuration per target. Unique hostname per target, with DNS being used to steer each target to your  server. Server is configured with a specific TCP parameters (e.g. congestion control, initial congestion window) per hostname.
* **Metric comparison**: report.ttfb, report.duration for each target.

#### Transport protocol comparison.
* **Objective**: compare latency impact of transport protocol (HTTP 1.1, HTTP2, QUIC, ..) for your traffic.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoints deployed on your server(s).
* **Diff**: transport protocol supported for each endpoint.
* **Metric comparison**: report.duration for each target.

#### Understanding the impact of payload size.
* **Objective**: compare latency impact of larger or smaller payload.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint(s) deployed on your server(s). 
* **Diff**: data payload size on each target.
* **Metric comparison**: report.duration for each target.

### Availability.
#### Network connectivity and server availability analysis.
* **Objective**: identify connectivity issues of your infrastructure.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on both your production servers, and significantly different ones. DNS is used to steer each target to a desired server location.
* **Diff**: server location. 
* **Metric comparison**: report.sc for each target. To filter out client last mile connectivity issues and global ISP outages, look for cases where only some targets have failed.

#### DNS provider comparison.
* **Objective**: compare DNS availability for different Auth DNS providers.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint deployed on your server(s).
* **Diff**: DNS names hosted on Auth DNS providers being compared, all resolving to an IP your HTTP server.
* **Metric comparison**: report.sc for each target. To filter out client last mile connectivity issues and global ISP outages, look for cases where only some targets have failed.

### Traffic modeling.
#### DNS resolvers discovery.
* **Objective**: understand recursive DNS resolvers used by your clients.
* **Recipe**: [http_get](https://github.com/Netflix/probnik/wiki/Recipes#http_get)
* **Targets**: HTTP(s) endpoint with a unique DNS hostname.
* **Diff**: none
* **Metric comparison**: client ip, reported from your server. Recursive DNS resolver ip reported from Auth DNS provider logs. Use unique DNS hostname as a correlation ID to build _client ip_ to _resolver ip_ map.