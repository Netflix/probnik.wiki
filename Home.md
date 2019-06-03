## What is Probnik?
Probnik is a simple but powerful measurement framework, allowing you to compare various alternatives for you network configuration from your clients. It is easy to integrate into your application, perform tests in the background, and get results analysis upon completion.

Probnik is NOT an "out-of-the-box" solution. It focuses on execution of tests against the given scenario, expecting a user to provide test recipe and collect results using their existing infrastructure. When set up correctly and coupled with a proper data analytics system it provides powerful insights on potential improvements of network communications in your app.

### Why have we built Probnik?
Probnik was initially built at Netflix, where a team tasked with improving performance of network requests needed a way to compare performance for current and potential infrastructure. Over time, use cases grew from latency optimization to availability monitoring, traffic modeling and prototyping of various configurations in our client request path.

## Architecture
![Architecture diagram ](https://doc-0o-3g-docs.googleusercontent.com/docs/securesc/eboth21tlof8dd2s6gtrkds3k8k36rr3/4rs5pldardlnj8vupevbagi1g3jd28id/1559592000000/01911657958767862391/18422569576582113642/1xc9tRW_JcJalm9nRIwz9R2JPdO-b5WXL?e=view&nonce=irboadig4lj46&user=18422569576582113642&hash=ku8g0jdpdpgnomjgo73c6d41i3rqr5ud)

### Probe
Probe is a sidecar agent, intended to be deployed as part of your client application. It's goal is to execute a series of "probes" (tests) according to a given test recipe, and report results to a caller.

### Recipe provider
Recipe provider hands out the test recipe to the Probe. Probnik project only specifies an interface a user needs to follow, with specific Recipes supported by Probe. The mechanics of requesting a recipe configuration to the application depends on a user scenario.

TODO: link to supported recipe formats

### Test targets
Test targets is a subject being tested. Depending on a test case, it could differ. Examples include an HTTP endpoint, ip address or DNS name. As test target deployment depends on user infrastructure, Probnik does not impose any limitations on deployment or implementation of test targets.

TODO: see list of supported test recipes and expected format of test targets.

### Analytics
One a Probe completes execution of a test recipe, it provides Probe Report to a caller. In a typical scenario, a client would then send the test report to an analytics system for analysis.

Probnik does not impose any requirements and does not provide implementation of analytics tools.

## Use cases
See the [Use Cases page](https://github.com/Netflix/probnik/wiki/Use-cases).




