## What is Probnik?
Probnik is a simple but powerful measurement framework, allowing you to compare various alternatives for your network configuration from your clients. It is easy to integrate into your application, performs tests in the background, sending a summary for analysis upon completion.

Probnik is NOT an "out-of-the-box" solution. The project focuses on execution of tests against the given scenario, expecting a user to provide test recipe and collect results using their existing infrastructure. When set up correctly and coupled with a proper data analytics system it provides powerful insights on potential improvements of network communications in your app.

### Why have we built Probnik?
Probnik was initially built at Netflix, where a team tasked with improving performance of network requests needed a way to compare network performance for current and potential infrastructure. Over time, use cases grew from latency optimization to availability monitoring, traffic modeling and prototyping.

## Architecture
Architecture diagram

Main components:
### Probe
Probe is a sidecar agent, intended to be deployed as part of you client application. It's goal is to execute a series of "probes" (tests) according to a given test recipe, and report results to a caller.

Probe is provided by the Probnik project.

### Recipe provider
Recipe provider hands out the test recipe to the Probe. Probnik project only specifies an interface a user needs to follow, with specific Recipes supported by Probe. The mechanics of requesting a recipe configuration to the application depends on a user scenario.

TODO: link to supported recipe formats

### Test targets
Test targets is a subject being tested. Depending on a test case, it could be either an HTTP endpoint, ip address or DNS name. As test target deployment depends on user infrastructure, Probnik does not impose any limitations on deployment or implementation of test targets.

TODO: see list of supported test recipes and expected format of test targets.

### Analytics


## Use cases


