Overview:
* [Supported search features](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics#supported-search-features)
* [Charging Stations along the route](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics#charging-stations-along-the-route)
* [Random route calculation](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics#random-route-calculation)

## Supported search features
We use the **HERE API** exclusively for routing (`NlpQueryResponse.queryObject="route"`). Currently we support the following query features:
* **A simple route from A to B**
* **A simple route to B**
    * we do not support the current GPS-position of the user, so we assume a certain location in Berlin (Germany) to be the current position of the user
    * This will result in the search for **a simple route from 'location in Berlin' to B**
* **A simple route from A to B with/without attribute/s**
    * This attributes could be:
        * charging stations along the route _(default: no stations)_
        * avoiding toll roads _(default: no avoiding)_
    * The user can use one or both at the same time
* **A random route with a specified length (from A)**
    * If the start location of the route is not defined, we will assume a certain location in Berlin (Germany) as the start location
    * The specified route length could be:
        * minimum length
        * maximum length
    * More details [here](https://github.com/amosproj/amos2021ws01-geo-data-search/wiki/HERE-API-Specifics#random-route-calculation)

## Charging Stations along the route

The HERE API needs much more informations to calculate the proper search for a route with charging stations along. We have preset a lot of requested electric-car-values in `backend.data.here.HereRoutingAttributes`:
* connectorTypes = iec62196Type2Combo
* freeFlowSpeedTable = 0,0.239,27,0.239,45,0.259,60,0.196,75,0.207,90,0.238,100,0.26,110,0.296,120,0.337,130,0.351,250,0.351
* trafficSpeedTable = 0,0.349,27,0.319,45,0.329,60,0.266,75,0.287,90,0.318,100,0.33,110,0.335,120,0.35,130,0.36,250,0.36 DELIMITER +
* auxiliaryConsumption = 1.8
* ascent = 9
* descent = 4.3
* makeReachable = true
* initialCharge = 48
* maxCharge = 80
* chargingCurve = 0,239,32,199,56,167,60,130,64,111,68,83,72,55,76,33,78,17,80,1
* maxChargeAfterChargingStation = 72

Please consider the HERE Developer Guide for more details: [EV-Routing with HERE](https://developer.here.com/documentation/routing-api/dev_guide/topics/use-cases/ev-routing.html)

## Random route calculation

We will search for random points in the requested distance 360° from the start location and then try to calculate a route to this point
* In case the start location of the route is not defined, we will assume a certain location in Berlin (Germany) as the start location
* When the search fails several times, we will increase/decrease the requested route length and try again
* If you want to modify the amount of attempts before increasing/decreasing the length, please modify this field: 
```Java
backend.data.here.RouteAttributesCalculator.MAX_RANDOM_POINTS_PER_DISTANCE= 3
```
* The requested length will be edited a several times before throwing an InvalidCalculationRequest
* To delay this exception please modify this field:
```Java
backend.data.here.RouteAttributesCalculator.MAX_RECURSIONS = 6
```