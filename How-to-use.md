As measurement goals and measured targets would differ, Probnik provides an implementation of a client agent and defines basic interfaces to get test recipe and send results. For practical usage defining and setting up test targets, recipe provider and analytics system is up to a user.

One of the typical scenarios for Probnik is comparing network latency or availability characteristics of different endpoints for your customers (e.g. different data centers). 

The setup would consist of 3 steps:
1. Set up HTTP endpoint(s) to respond to HTTP GET requests on your servers, e.g.:

```
HTTP GET https://dc1.myapi.com/data?size=5000

> HTTP 200 on success, 5KB payload
```

2.  Set up another HTTP endpoint to provide a recipe to test, listing available choices:

```
HTTP GET https://myapi.com/recipe

HTTP 200, JSON
{
    "next": 0,
    "pulse_timeout": 15000,
    "pulse_delay": 2000,
    "targets": [{
            "name": "Datacenter 1",
            "target": "https://dc1.myapi.com/data?size=5000"
        }, {
            "name": "Datacenter 2",
            "target": "https://dc2.myapi.com/data?size=5000"
        }],
    "pulses": 3,
    "name": "My Test Recipe",
    "type": "http_get",
    "ctx": {
        "ts": 1558997335285
    }
}
```

**Note:** setting up a working HTTP endpoint to provide a Probnik recipe is optional. An alternative is to send a static configuration with your application. However, we recommend setting up an endpoint, as it gives you the ability to control frequency of tests, as well as tests difference recipes in parallel.

3. Configure you application to run Probnik:
Include `probnik.js` in your application, or use ES6 , then configure it to run as shown below:
```
    function onComplete(report) {
        console.log("Probe ${report.name} report: " + JSON.stringify(report));
    }

    // probnik = require("probnik")
    var recipeProvider = new probnik.RestRecipeProvider("https://myapi.com/recipe"),
        p = new probnik.BrowserProbnik(recipeProvider, onComplete);
    p.start();
```

You can refer to a demo in the Probnik repo for an example of such setup.